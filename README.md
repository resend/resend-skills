<img width="432" height="187" alt="ascii-text-art" src="https://github.com/user-attachments/assets/72f8ab6b-dafd-436c-bacb-d49c20d3f0be" />

# Resend Skills

A collection of skills for AI coding agents following the [Agent Skills](https://agentskills.io) format. Available as a plugin for Claude Code, Cursor, and any [Agent Plugins](https://agent-plugins.org) client. Includes an MCP server for tool access.

## Install

```bash
npx skills add resend/resend-skills
```
Then select the ones you wish to install.


## Available Skills

| Skill | Description | Source |
|---|---|---|
| [`resend`](./skills/resend) | Resend email API | Authored here |
| [`agent-email-inbox`](./skills/agent-email-inbox) | Secure email inbox for AI agents | Authored here |
| [`resend-cli`](./skills/resend-cli) | Operate Resend from the terminal  | Synced from [resend/resend-cli](https://github.com/resend/resend-cli) |
| [`react-email`](./skills/react-email) | Build HTML emails with React components | Synced from [resend/react-email](https://github.com/resend/react-email) |
| [`email-best-practices`](./skills/email-best-practices) | Guidance for building deliverable, compliant, user-friendly emails | Synced from [resend/email-best-practices](https://github.com/resend/email-best-practices) |

## MCP Server

The plugin registers Resend's hosted [MCP server](https://github.com/resend/resend-mcp) at `https://mcp.resend.com/mcp` (streamable HTTP), giving agents tool access to the full Resend API. It authenticates via OAuth — your client walks you through sign-in on first connect, so no API key or header configuration is needed.

## Plugins

This repo follows the [Agent Plugins](https://agent-plugins.org) open standard: `plugin.json` and `mcp.json` at the root, skills in `skills/`. Any conformant client can load it.

It also serves as a plugin for these platforms through their own manifests:

- **Claude Code** — `.claude-plugin/`
- **Cursor** — `.cursor-plugin/`
- **Grok** — `.grok-plugin/`

## Editing skills

Skills marked **"Authored here"** can be edited directly in this repo.

Skills marked **"Synced from"** are automatically synced from their source repos. **Do not edit them here** — changes will be overwritten on the next sync. Edit in the source repo instead.

## Prerequisites

- A Resend account with a verified domain
- For agent access, connect the [remote MCP server](https://resend.com/docs/mcp-server) with OAuth. No API key is needed.
- For SDK or direct API calls, [create an API key](https://resend.com/api-keys) and set `RESEND_API_KEY` in your server's secrets. Never paste the key in chat or a shell command.

## License

MIT
