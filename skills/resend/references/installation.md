# Resend SDK Installation Guide

Always install the latest SDK version to ensure you have support for all features including webhook verification (`webhooks.verify()`), email receiving (`emails.receiving.get()`), and domain claiming (`domains.claims.*`). Older versions may not include these methods.

## Minimum SDK Versions

These are the minimum versions required for full functionality (sending, receiving, and webhook verification). Always prefer the latest version when possible.

| Language | Package | Min Version | Install |
|----------|---------|-------------|---------|
| Node.js | `resend` | >= 6.14.0 | `npm install resend` |
| Python | `resend` | >= 2.34.0 | `pip install resend` |
| Go | `resend-go/v4` | >= 4.0.0 | `go get github.com/resend/resend-go/v4` |
| Ruby | `resend` | >= 1.6.0 | `gem install resend` |
| PHP | `resend/resend-php` | >= 1.1.0 | `composer require resend/resend-php` |
| Rust | `resend-rs` | >= 0.26.1 | `cargo add resend-rs` |
| Java | `resend-java` | >= 4.16.0 | See [Maven/Gradle](#java) below |
| .NET | `Resend` | >= 0.2.1 | `dotnet add package Resend` |

> **If the project already has a Resend SDK installed**, check the version and upgrade if it's below the minimum. Older SDKs may be missing `webhooks.verify()`, `emails.receiving.get()`, or `domains.claims.*`, which power webhook security, inbound email, and domain claiming.

Inboxes (`inboxes.*`) need Node.js `resend` >= 6.36.0 or Python `resend` >= 2.51.0. For the other languages, install the latest version. See [inboxes.md](inboxes.md).

Idempotency keys on `events.send` need Node.js `resend` >= 6.42.0 or Python `resend` >= 2.57.0. See [events.md](events.md#idempotency-keys-on-send).

Security checks (`securityChecks.*`) need Node.js `resend` >= 6.51.0, Python `resend` >= 2.61.0, Ruby `resend` >= 1.25.0, Go `resend-go/v4` >= 4.20.0 or .NET `Resend` >= 0.34.0. See [security-checks.md](security-checks.md#sdk-methods).

## Detecting Project Language

Check for these files to determine the project's language/framework:

| File | Language | SDK |
|------|----------|-----|
| `package.json` | Node.js/TypeScript | resend |
| `requirements.txt` or `pyproject.toml` | Python | resend |
| `go.mod` | Go | resend-go/v4 |
| `Gemfile` | Ruby | resend |
| `composer.json` | PHP | resend/resend-php |
| `Cargo.toml` | Rust | resend-rs |
| `pom.xml` or `build.gradle` | Java | resend-java |
| `*.csproj` or `*.sln` | .NET | Resend |
| `mix.exs` | Elixir | resend |

## Installation Commands

### Node.js

```bash
npm install resend
```

Alternative package managers:
```bash
yarn add resend
pnpm add resend
bun add resend
```

### Python

```bash
pip install resend
```

### Go

```bash
go get github.com/resend/resend-go/v4
```

### Ruby

```bash
gem install resend
```

Or add to Gemfile:
```ruby
gem 'resend'
```

### PHP

```bash
composer require resend/resend-php
```

### Rust

```bash
cargo add resend-rs
cargo add tokio -F macros,rt-multi-thread
```

### Java

Gradle:
```gradle
implementation 'com.resend:resend-java:4.16.0'
```

Maven:
```xml
<dependency>
  <groupId>com.resend</groupId>
  <artifactId>resend-java</artifactId>
  <version>4.16.0</version>
</dependency>
```

### .NET

```bash
dotnet add package Resend
```

### Elixir

Add to `mix.exs`:
```elixir
def deps do
  [
    {:resend, "~> 0.4.0"}
  ]
end
```

## API Key Setup

Read `RESEND_API_KEY` from the server environment or a private secret binding. If it's missing, ask the user to [create an API key](https://resend.com/api-keys) and set it in their project's secrets.

For local development, have the user edit an untracked, gitignored `.env` file and make sure the server loads it. Never ask for the key in chat, print it, or put it in a command, source code, or a client bundle.

## cURL (No SDK)

For quick tests or languages without an SDK, use the REST API directly:

```bash
curl -X POST 'https://api.resend.com/emails' \
  -H "Authorization: Bearer $RESEND_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
    "from": "Acme <onboarding@resend.dev>",
    "to": ["delivered@resend.dev"],
    "subject": "hello world",
    "html": "<p>it works!</p>"
  }'
```
