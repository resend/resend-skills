# Events

## Overview

Events are named signals that can trigger automations and track contact activity. Define an event with an optional schema, then send it to associate it with a contact. Events are the primary way to start automation workflows.

## SDK Methods

### Node.js

| Operation | Method | Notes |
|-----------|--------|-------|
| Create | `resend.events.create(params)` | Define a new event with optional schema |
| Get | `resend.events.get(identifier)` | By ID (UUID) or event name |
| List | `resend.events.list(params?)` | Cursor-paginated |
| Update | `resend.events.update(params)` | Only `schema` can be updated |
| Delete | `resend.events.remove(identifier)` | By ID or event name |
| Send | `resend.events.send(params)` | Fire an event for a contact |

### Python

`resend.Events.create/get/list/update/remove/send` — same operations with snake_case params.

## Event Schema

Events can have an optional schema — a flat key/type map that defines the expected payload structure.

Supported types: `string`, `number`, `boolean`, `date`

```typescript
const { data, error } = await resend.events.create({
  name: 'order.completed',
  schema: {
    order_id: 'string',
    total: 'number',
    is_first_order: 'boolean',
    completed_at: 'date',
  },
});
```

```python
event = resend.Events.create({
    "name": "order.completed",
    "schema": {
        "order_id": "string",
        "total": "number",
        "is_first_order": "boolean",
        "completed_at": "date",
    },
})
```

Schema is optional — events without a schema accept any payload.

## Sending Events

Send an event to associate it with a contact. Provide either `contactId` (Node.js) / `contact_id` (Python) or `email` — exactly one, mutually exclusive.

```typescript
const { data, error } = await resend.events.send({
  event: 'order.completed',
  contactId: 'contact_abc123',
  payload: {
    order_id: 'ord_789',
    total: 99.99,
    is_first_order: true,
    completed_at: '2026-04-10T12:00:00Z',
  },
});
```

```python
resend.Events.send({
    "event": "order.completed",
    "email": "customer@example.com",  # or "contact_id": "contact_abc123"
    "payload": {
        "order_id": "ord_789",
        "total": 99.99,
        "is_first_order": True,
        "completed_at": "2026-04-10T12:00:00Z",
    },
})
```

Returns `202 Accepted` — the event is processed asynchronously.

## Idempotency Keys on Send

Every accepted event starts a run in each automation it triggers. When the same event is sent twice (a job retrying after a timeout, a queue delivering a message again, a webhook arriving twice), the contact goes through the automation twice and can get the same email twice. Send an idempotency key on every `events.send` that can be retried.

Build the key from what the event is about, like `order_created/<order_id>`, so every retry of that event carries the same key. A random key per request only catches a retry of that one request.

```typescript
const { data, error, headers } = await resend.events.send(
  {
    event: 'order.created',
    email: 'customer@example.com',
    payload: { order_id: 'ord_789' },
  },
  { idempotencyKey: 'order_created/ord_789' },
);

const replayed = headers?.['idempotent-replayed'] === 'true';
```

```python
resend.Events.send({
    "event": "order.created",
    "email": "customer@example.com",
    "payload": {"order_id": "ord_789"},
}, options={"idempotency_key": "order_created/ord_789"})
```

The key needs Node.js `resend` 6.42.0 or later, or Python `resend` 2.57.0 or later.

| Key Facts | |
|-----------|---|
| **Format** | `<event-type>/<entity-id>` (e.g., `order_created/<order-id>`) |
| **Length** | 1 to 256 characters |
| **Expiration** | 24 hours |
| **Scope** | Event name + contact. The same key on another event or contact is a separate request |
| **Contact matching** | `email` and `contact_id` compare case-insensitively. The same contact sent once by `contact_id` and once by `email` counts as two |
| **Same key + any payload** | Returns the first successful (2xx) response and starts no runs. The response has the `idempotent-replayed: true` header. Unlike emails, a changed payload is not an error |
| **Failed first request** | Not stored. Retry it with the same key |
| **Same key while the first request runs** | Returns 409 `concurrent_idempotent_requests` |

The key only covers the same event within 24 hours. To keep a contact from going through an automation again across separate events, or after 24 hours, the automation needs its own rule for repeat entries: that is set on the automation, not on the event.

## Update and Delete

Only the `schema` field can be updated. Set to `null` to clear it. Get, update, and delete all accept either the event ID (UUID) or event name as `identifier`.

```typescript
// Update schema
const { data, error } = await resend.events.update({
  identifier: 'order.completed',
  schema: { order_id: 'string', total: 'number' },
});

// Clear schema
const { data, error } = await resend.events.update({
  identifier: 'order.completed',
  schema: null,
});

// Delete by name
const { data, error } = await resend.events.remove('order.completed');
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Event name starting with `resend:` | The `resend:` prefix is reserved for system events |
| Providing both `contactId`/`contact_id` and `email` on send | Provide exactly one — not both |
| Providing neither `contactId`/`contact_id` nor `email` on send | Exactly one is required to associate the event with a contact |
| Expecting synchronous response from send | Send returns `202 Accepted` — processing is async |
| Retrying send without an idempotency key | Pass `idempotencyKey` / `idempotency_key` built from the event's own ID, or a retry starts a second automation run |
| Expecting a changed payload under the same key to start a new run | Same key + event + contact within 24 hours is always a replay. Use a new key for a new event |
| Trying to update the event name | Only `schema` can be updated — delete and recreate for name changes |
| Schema type mismatch in payload | Payload values should match the schema types (`string`, `number`, `boolean`, `date`) |
| Not checking `error` in Node.js | SDK returns `{ data, error }`, does not throw — always destructure and check |
