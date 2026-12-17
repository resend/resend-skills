# Security Checks

Automated checks on the team's security: MFA, admins, members, API keys, authorized apps, and SDK versions. Each check passes, fails, or is `unknown`, and lists what makes it fail. Every endpoint needs a full access API key.

## SDK Methods

| Operation | Node.js | Python |
|-----------|---------|--------|
| List | `resend.securityChecks.list()` | `resend.SecurityChecks.list()` |
| Get | `resend.securityChecks.get(id)` | `resend.SecurityChecks.get(id)` |
| Recheck | `resend.securityChecks.recheck()` | `resend.SecurityChecks.recheck()` |

Method naming per SDK: Ruby `Resend::SecurityChecks.list`, Go `client.SecurityChecks.List()`, PHP `$resend->securityChecks->list()`, Java `resend.securityChecks().list()`, .NET `resend.SecurityCheckListAsync()`, Rust `resend.security_checks.list().await`.

## Check IDs

| ID | Title | Severity | Passes when |
|----|-------|----------|-------------|
| `team.mfa_required` | Team MFA enforcement | high | The team enforces MFA |
| `team.owner_ratio` | Admin count | high | Teams of 11 to 20 members have at most half as admins, larger teams at most 30% |
| `members.mfa_enabled` | Member MFA | high | Every member has MFA enabled |
| `members.recently_signed_in` | Member sign-ins | low | Every member who joined over 90 days ago signed in within 90 days |
| `api_keys.least_privilege` | API key permissions | medium | No full access key older than 30 days only sent emails in the last 30 days |
| `api_keys.recently_used` | API key usage | low | Every key older than 30 days was used in the last 30 days |
| `oauth_grants.recently_used` | Authorized app usage | low | Every app authorized over 30 days ago was used in the last 30 days |
| `sdks.up_to_date` | Resend client versions | medium | Under 20% of SDK and CLI requests in 7 days come from a major version behind, and none from a version with a known security issue |

The `criteria` field of each check gives the full rule.

The API may add checks. Treat the ID as a string and handle IDs you don't know.

## List Security Checks

`GET /security-checks`

Returns every check, with the result of its latest run. Takes no parameters. The list is never paginated: `has_more` is always `false`.

```typescript
const { data, error } = await resend.securityChecks.list();

if (error) {
  console.error(error);
  return;
}

for (const check of data.data) {
  console.log(`${check.id}: ${check.status} (${check.finding_count} findings)`);
}
```

## Get a Security Check

`GET /security-checks/:id`

An unknown ID returns a 404.

```typescript
const { data, error } = await resend.securityChecks.get('api_keys.recently_used');

if (error) {
  console.error(error);
  return;
}

for (const finding of data.findings) {
  console.log(`${finding.object} ${finding.name}`);
}
```

## Recheck

`POST /security-checks/recheck`

Runs every check again, in the background, and returns `202` with `{ "object": "security_check_recheck" }`. Results are usually ready within a minute: poll the list until `evaluated_at` changes. A recheck within 15 seconds of the last one starts no new run, and a recheck while a run is queued joins it.

The team can run the checks 10 times an hour and 50 times a day, counting the dashboard and the MCP server. Past that the API returns `429` with `name: "rate_limit_exceeded"` and a `retry-after` header in seconds.

```typescript
const { error } = await resend.securityChecks.recheck();

if (error) {
  console.error(error);
  return;
}
```

## Response Fields

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `object` | string | No | Always `"security_check"` |
| `id` | string | No | The check ID |
| `severity` | string | No | `high`, `medium` or `low`: how much the check counts toward the security score |
| `status` | string | No | `passed`, `failed` or `unknown`. `unknown` means the check hasn't run yet, or couldn't reach a result |
| `title` | string | No | The check's name |
| `description` | string | No | What the current status means |
| `criteria` | string | No | How the check decides. The same for every status |
| `dashboard_url` | string \| null | Yes | The dashboard page where the check can be fixed |
| `evaluated_at` | timestamp \| null | Yes | When the check last ran. `null` if it hasn't run yet |
| `status_changed_at` | timestamp \| null | Yes | When the status last changed. `null` if it hasn't run yet |
| `finding_count` | number | No | How many things make the check fail, including ones not in `findings` |
| `findings` | array | No | Up to 100 of the things that make the check fail |

Each finding has `object`, `id` and `name`. `object` is `api_key`, `oauth_grant` or `sdk_version`. An `sdk_version` finding also has `latest_version`, `api_key_names` (up to 10) and `caller_count`; each is `null` for a result saved before the check recorded it.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Using an API key with sending access only | Every endpoint needs a full access API key |
| Reading `findings.length` as the number of problems | Use `finding_count`. `findings` holds at most 100, and member findings are never listed |
| Expecting findings for `members.*` checks | Findings about members are never listed; only `finding_count` counts them. Send the user to `dashboard_url` |
| Reading results right after a recheck | The recheck runs in the background. Poll the list until `evaluated_at` changes |
| Rechecking in a loop | The team gets 10 rechecks an hour and 50 a day. Handle `429` and wait for `retry-after` |
| Expecting a key used since the last run in `api_keys.recently_used` | A key or OAuth app used since the check last ran is left out of `findings` |
