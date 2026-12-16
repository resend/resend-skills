# API Keys

Create, list, update, and delete API keys programmatically. No get endpoint exists.

## SDK Methods

| Operation | Node.js | Python |
|-----------|---------|--------|
| Create | `resend.apiKeys.create(params)` | `resend.ApiKeys.create(params)` |
| List | `resend.apiKeys.list(params?)` | `resend.ApiKeys.list()` |
| Update | `resend.apiKeys.update(id, params)` | `resend.ApiKeys.update(params)` |
| Delete | `resend.apiKeys.remove(id)` | `resend.ApiKeys.remove(id)` |

## Create Parameters

**Required:** `name`

**Optional:** `permission`, `domainId`

- `permission`: `"full_access"` (default) or `"sending_access"`
- `domainId`: only applies when `permission` is `"sending_access"` — scopes the key to a single domain
- `name`: max 50 characters

## Update Parameters

**Required:** `name`

Only `name` can be changed. `permission` and `domainId` are fixed at creation — recreate the key to change either.

## Handling the New Token

The create response holds the new key's `token`. It is returned only once. Write it straight to the user's secret store. Never print it, log it or show it to the user. Report the key `id` in place of the token. The examples append it to `.env.local`. Before you write to that file, make sure `.gitignore` covers it.

## Examples

### Node.js

```typescript
import { appendFileSync } from 'node:fs';
import { Resend } from 'resend';
const resend = new Resend(process.env.RESEND_API_KEY);

// Create a domain-scoped sending key
const { data, error } = await resend.apiKeys.create({
  name: 'Production Sending Key',
  permission: 'sending_access',
  domainId: 'd_abc123',
});

if (error) {
  console.error(error);
  return;
}

// The token is returned only once. Write it to the secret store, never to output.
appendFileSync('.env.local', `\nRESEND_SENDING_KEY=${data.token}\n`, { mode: 0o600 });
console.log('Created key', data.id);

// List all keys (tokens are NOT included in list response)
const { data: keys, error: listError } = await resend.apiKeys.list();

// Rename a key (only `name` is patchable)
const { data: updated, error: updateError } = await resend.apiKeys.update('api_key_id', {
  name: 'Production Sending Key v2',
});

// Delete a key
const { data: deleted, error: deleteError } = await resend.apiKeys.remove('api_key_id');
```

### Python

```python
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

# Create a domain-scoped sending key
key = resend.ApiKeys.create({
    "name": "Production Sending Key",
    "permission": "sending_access",
    "domain_id": "d_abc123",
})

# The token is returned only once. Write it to the secret store, never to output.
fd = os.open(".env.local", os.O_WRONLY | os.O_CREAT | os.O_APPEND, 0o600)
with os.fdopen(fd, "a") as f:
    f.write(f"\nRESEND_SENDING_KEY={key['token']}\n")
print(f"Created key {key['id']}")

# List all keys
keys = resend.ApiKeys.list()

# Rename a key (only "name" is patchable)
resend.ApiKeys.update({
    "id": "api_key_id",
    "name": "Production Sending Key v2",
})

# Delete a key
resend.ApiKeys.remove("api_key_id")
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Not storing the token on create | The token is returned **once**. Write it to the secret store immediately |
| Printing or logging the token | It puts a live key in logs and in the agent's context. Write it to the secret store and report the key `id` in place of the token |
| Expecting a get endpoint | Doesn't exist — list returns metadata only (no tokens) |
| Trying to update `permission` or `domainId` | Only `name` can be patched — recreate the key to change scope |
| Setting `domainId` with `full_access` | `domainId` only applies to `sending_access` keys |
| Calling `.delete()` instead of `.remove()` | Node.js SDK uses `.remove()` for all delete operations |
| Ignoring `error` return | Node.js SDK returns `{ data, error }` — always check `error` |
| Name over 50 characters | `name` has a 50-character limit |

## Response Fields

List returns metadata for each key:

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | API key ID |
| `name` | string | Display name |
| `created_at` | string | Creation timestamp |
| `last_used_at` | string \| null | Last time the key was used (null if never used) |
