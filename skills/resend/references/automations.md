# Automations

## Overview

Automations are event-driven workflows composed of steps connected in a directed graph. Each automation has a trigger step that starts the flow, followed by action steps (send email, delay, wait for event, condition, contact update, contact delete, add to segment, topic update).

Automations are created in a `disabled` state by default. Set `status: "enabled"` to publish the latest workflow and turn the automation on (see [Enable an Automation](#enable-an-automation)).

## SDK Methods

### Node.js

| Operation | Method | Notes |
|-----------|--------|-------|
| Create | `resend.automations.create(params)` | Returns automation ID |
| Get | `resend.automations.get(id)` | Returns full automation with steps and connections |
| List | `resend.automations.list(params?)` | Filter by `status`, cursor-paginated |
| Update | `resend.automations.update(params)` | Partial update — name, status, or steps+connections |
| Duplicate | `resend.automations.duplicate(id)` | Copies steps and connections, returns the new automation ID |
| Delete | `resend.automations.remove(id)` | Permanent |
| Stop | `resend.automations.stop(id)` | Sets status to `disabled` |
| List Runs | `resend.automations.runs.list({ automationId, status? })` | Filter by run status |
| Get Run | `resend.automations.runs.get({ automationId, runId })` | Returns run with executed steps |

### Python

`resend.Automations.create/get/list/update/remove/duplicate/stop` — same operations with snake_case params.

## Graph Model

An automation is a directed graph of **steps** connected by **connections**.

### Steps

Each step has a `key` (unique within the graph), a `type`, and a `config` object whose shape depends on the type.

| Type | Config | Description |
|------|--------|-------------|
| `trigger` | `{ event_name: string }` | Entry point — fires when the named event occurs |
| `send_email` | `{ template: { id: string, variables?: object }, subject?: string, from?: string, reply_to?: string }` | Sends an email using a published template |
| `delay` | `{ duration: string }` | Pauses the run. `duration` is human-readable (e.g. `"30 minutes"`, `"3 days"`) |
| `wait_for_event` | `{ event_name: string, timeout?: string, filter_rule?: object }` | Waits for an event. `timeout` is human-readable (e.g. `"1 hour"`). `filter_rule` uses the same rule tree as `condition` but restricted to `event.*` fields |
| `condition` | Rule tree (see below) | Branches based on contact data |
| `contact_update` | `{ first_name?, last_name?, unsubscribed?, properties? }` | Updates the contact |
| `contact_delete` | `{}` | Deletes the contact |
| `add_to_segment` | `{ segment_id: string }` | Adds the contact to a segment |
| `topic_update` | `{ topic_id: string, subscription: "opt_in" \| "opt_out" }` | Opts the contact in or out of one topic |

### Update topic subscription

Use `topic_update` to opt the run's contact in or out of one topic. One topic per step. It has a single `default` outgoing connection.

Opting in does not clear a global unsubscribe. Opting out of every topic does not set one. The subscription is saved before the next step, so a following `send_email` on that topic uses the new value. A missing or deleted topic is rejected with a 422 when the automation is saved.

When the step finishes, output has `contact_id`, `topic_id`, `subscription`, and `changed`. `changed` is false when the contact's subscription already matched.

```typescript
steps: [
  { key: 'trigger', type: 'trigger', config: { event_name: 'user.signed_up' } },
  { key: 'opt_in', type: 'topic_update', config: { topic_id: 'topic_xxx', subscription: 'opt_in' } },
  { key: 'welcome', type: 'send_email', config: { template: { id: 'tmpl_123' } } },
],
connections: [
  { from: 'trigger', to: 'opt_in' },
  { from: 'opt_in', to: 'welcome' },
],
```

### Contact fields in send_email

The template only reads the variables the step maps. To greet the contact by name, the template declares a variable (e.g. `USER_FIRST_NAME` with fallback `there`) and the step maps it with `{ var: 'contact.first_name' }`. The variable can't be called `FIRST_NAME`: that name is reserved, so the template rejects it.

```typescript
{
  key: 'welcome',
  type: 'send_email',
  config: {
    template: {
      id: 'tmpl_welcome',
      variables: { USER_FIRST_NAME: { var: 'contact.first_name' } },
    },
  },
}
```

Never write `{{{contact.first_name}}}` or `{{{contact.first_name|there}}}` in the template: that is broadcast syntax and the step fails to send. Custom properties map the same way, e.g. `{ var: 'contact.properties.plan' }`. Event data uses `{ var: 'event.<field>' }`.

### Rule Tree (condition & filter_rule)

Leaf nodes: `{ "type": "rule", "field": "<namespace>.<key>", "operator": "<op>", "value": "<val>" }`

Groups: `{ "type": "and" | "or", "rules": [...] }` for nesting.

Supported operators: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `contains`, `starts_with`, `ends_with`, `exists`, `is_empty`. The `exists` and `is_empty` operators require no `value`.

For `condition` steps, fields use the `contact.*`, `event.*`, or `wait_events.*` namespaces (e.g. `contact.properties.plan`). For `filter_rule` in `wait_for_event`, fields use `event.*` or `contact.*` (e.g. `event.status`).

### Connections

Connections link steps by their `key`. Each connection has a `type`:

| Connection Type | Use |
|-----------------|-----|
| `default` | Normal flow between steps |
| `condition_met` | Branch when condition is true |
| `condition_not_met` | Branch when condition is false |
| `timeout` | Branch when `wait_for_event` times out |
| `event_received` | Branch when `wait_for_event` receives the event |

## Examples

### Create an Automation

```typescript
const { data, error } = await resend.automations.create({
  name: 'Welcome Series',
  status: 'enabled',
  steps: [
    {
      key: 'trigger_signup',
      type: 'trigger',
      config: { event_name: 'user.signed_up' },
    },
    {
      key: 'send_welcome',
      type: 'send_email',
      config: {
        template: { id: 'tmpl_abc123' },
        from: 'Acme <hello@acme.com>',
        subject: 'Welcome to Acme!',
      },
    },
    {
      key: 'wait_3_days',
      type: 'delay',
      config: { duration: '3 days' },
    },
    {
      key: 'send_followup',
      type: 'send_email',
      config: {
        template: { id: 'tmpl_def456' },
        from: 'Acme <hello@acme.com>',
        subject: 'Getting started with Acme',
      },
    },
  ],
  connections: [
    { from: 'trigger_signup', to: 'send_welcome' },
    { from: 'send_welcome', to: 'wait_3_days' },
    { from: 'wait_3_days', to: 'send_followup' },
  ],
});
```

```python
automation = resend.Automations.create({
    "name": "Welcome Series",
    "status": "enabled",
    "steps": [
        {"key": "trigger_signup", "type": "trigger", "config": {"event_name": "user.signed_up"}},
        {"key": "send_welcome", "type": "send_email", "config": {
            "template": {"id": "tmpl_abc123"},
            "from": "Acme <hello@acme.com>",
            "subject": "Welcome to Acme!",
        }},
        {"key": "wait_3_days", "type": "delay", "config": {"duration": "3 days"}},
        {"key": "send_followup", "type": "send_email", "config": {
            "template": {"id": "tmpl_def456"},
            "from": "Acme <hello@acme.com>",
            "subject": "Getting started with Acme",
        }},
    ],
    "connections": [
        {"from": "trigger_signup", "to": "send_welcome"},
        {"from": "send_welcome", "to": "wait_3_days"},
        {"from": "wait_3_days", "to": "send_followup"},
    ],
})
```

### Conditional Branching

```typescript
const { data, error } = await resend.automations.create({
  name: 'Onboarding with condition',
  status: 'enabled',
  steps: [
    { key: 'trigger', type: 'trigger', config: { event_name: 'user.signed_up' } },
    {
      key: 'check_plan',
      type: 'condition',
      config: { type: 'rule', field: 'contact.properties.plan', operator: 'eq', value: 'pro' },
    },
    { key: 'send_pro', type: 'send_email', config: { template: { id: 'tmpl_pro' }, from: 'Acme <hello@acme.com>' } },
    { key: 'send_free', type: 'send_email', config: { template: { id: 'tmpl_free' }, from: 'Acme <hello@acme.com>' } },
  ],
  connections: [
    { from: 'trigger', to: 'check_plan' },
    { from: 'check_plan', to: 'send_pro', type: 'condition_met' },
    { from: 'check_plan', to: 'send_free', type: 'condition_not_met' },
  ],
});
```

### Update an Automation

When updating the workflow graph, both `steps` and `connections` must be provided together. They replace the workflow and delete any pending draft. You can update `name` or `status` independently.

```typescript
// Enable/disable without changing the graph
const { data, error } = await resend.automations.update({
  id: 'aut_abc123',
  status: 'disabled',
});
```

```typescript
// Update the full graph (steps + connections required together)
const { data, error } = await resend.automations.update({
  id: 'aut_abc123',
  steps: [/* full step array */],
  connections: [/* full connections array */],
});
```

### Enable an Automation

```typescript
const { data, error } = await resend.automations.update({
  id: 'aut_abc123',
  status: 'enabled',
});
```

If the automation is off (`disabled` or `draining`), enabling checks its latest workflow (the pending draft, if any), publishes it, and turns the automation on. If it is already `enabled`, nothing changes and a pending draft stays unpublished.

When a check fails, nothing is published and the status stays the same. The API returns one error at a time:

| Status | Code | Message |
|--------|------|---------|
| 422 | `validation_error` | `` This automation has no steps to run. Send `steps` and `connections` in a PATCH request, then enable it. `` |
| 422 | `validation_error` | `` This automation has no trigger step. Send `steps` and `connections` with a trigger, then enable it. `` |
| 422 | `validation_error` | `Connect the trigger to at least one step.` |
| 422 | `validation_error` | `Step "<key>": <message>` (for example, a `send_email` step whose template is not published) |
| 409 | `resource_locked` | `The automation changed while it was being enabled. Try again.` |

Fix the problem and enable again. On a 409, retry the same request.

### List and Monitor Runs

```typescript
// List runs, optionally filter by status
const { data: runs } = await resend.automations.runs.list({
  automationId: 'aut_abc123',
  status: 'running,failed',  // comma-separated: running, completed, failed, cancelled
});

// Get a specific run with executed step details
const { data: run } = await resend.automations.runs.get({
  automationId: 'aut_abc123',
  runId: 'run_def456',
});
// run.steps[].status, run.steps[].output, run.steps[].error
```

### Stop an Automation

```typescript
const { data, error } = await resend.automations.stop('aut_abc123');
// data.status === 'disabled'
```

### Duplicate an Automation

```typescript
const { data, error } = await resend.automations.duplicate('aut_abc123');
// data.id is the new automation's ID
// The copy starts disabled, named "<original name> (Copy)"
// It does not run until you enable it
```

## Constraints

- Max **150 steps** per automation
- At least **one trigger step** required
- Steps and connections must be provided **together** when updating the graph
- `key` must be unique within the automation
- Connections reference steps by `key`

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Creating without a trigger step | Every automation needs at least one step with `type: "trigger"` |
| Updating steps without connections (or vice versa) | When changing the graph, provide both `steps` and `connections` together |
| Using `ref` or `edges` (old naming) | Use `key` for step identifiers and `connections` for links between steps |
| Using `template_id` in send_email config | Use `template: { id: "..." }` — template is a nested object |
| `{{{contact.first_name}}}` or `{{{contact.first_name\|there}}}` in the template | Broadcast-only syntax. Declare a template variable and map it in `template.variables` with `{ var: 'contact.first_name' }` |
| Using `seconds` in delay config (old naming) | Use `duration` (e.g. `"30 minutes"`) — `seconds` is no longer accepted |
| Forgetting to enable the automation | Automations default to `disabled` — set `status: "enabled"` on create or update |
| Enabling returns 422 with `Step "<key>": <message>` | Turning an automation on (from `disabled` or `draining`) checks each `send_email` step against its template's current published version. The message names only the first failing step. Fix the template (and publish it) or the step, then enable again. Repeat until it turns on |
| Expecting a duplicate to run right away | The copy starts `disabled`. Set `status: "enabled"` to publish its workflow and turn it on |
| Expecting a pending draft to survive a graph update | Sending `steps` and `connections` replaces the workflow and deletes any pending draft |
| Not checking `error` in Node.js | SDK returns `{ data, error }`, does not throw — always destructure and check |
