# MimikFlow MCP, plugins and agent skills

[![MimikFlow MCP connector](https://glama.ai/mcp/connectors/com.mimikflow/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.mimikflow/mcp)

Homepage: https://mimikflow.com/features/mcp (EN) - https://mimikflow.com/fonctionnalites/mcp (FR)

MimikFlow is an AI SDR that finds hot leads (dated buying signals such as fundraising, hiring or a new role, people engaging with your posts or your competitors' posts, profile visitors) and works them across LinkedIn, email and WhatsApp, finds their phone numbers for a call list until the meeting is booked. An AI setter answers replies, handles objections and books meetings into your calendar.

This repository is the public distribution package for the **MimikFlow remote MCP server**: connector manifests, a Claude Code / Codex plugin, and two Agent Skills. It contains no application code.

## Connect

| | |
|---|---|
| **Server URL** | `https://mimikflow.com/api/mcp` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.1 (PKCE, S256), discovered automatically |
| **Documentation** | https://mimikflow.com/features/mcp (EN) - https://mimikflow.com/fonctionnalites/mcp (FR) |
| **Privacy policy** | https://mimikflow.com/privacy |
| **Support** | hello@mimikflow.com |

Add the bare URL as a custom connector in any MCP client (Claude, ChatGPT, Cursor, Claude Code, Codex, Gemini CLI). The client discovers OAuth and opens a consent screen on mimikflow.com; there is no API key to paste.

## What the connector does

- **Hot leads**: who is hot right now and why (buying signal, post engagement, profile visit, with dates), and who to call first.
- **Multichannel**: follow a prospect across LinkedIn, email and WhatsApp from one thread, with a call list of phone numbers found for the user to call; add hot leads to the email sequence, look up a phone number.
- **Decide**: drafts waiting for approval, conversations handed to a human, replies to send.
- **Monitor**: account overview, pipeline stats, campaigns, meetings booked.
- **Configure and feed**: targeting, campaign profile, pipeline settings; search prospects and add them to a campaign.

MimikFlow keeps prospecting on schedule; the assistant surfaces what needs a human decision. It never widens permissions, plan access or sending limits.

## Agent Skills

Two skills in [`skills/`](skills/), in the [Agent Skills](https://agentskills.io) format (`SKILL.md` with `name` and `description`). Both need the MimikFlow connector above.

| Skill | What it does |
|---|---|
| [`hot-leads-daily-rundown`](skills/hot-leads-daily-rundown/SKILL.md) | Morning brief: hot leads and why, who to call, drafts to approve, conversations waiting for you, today's meetings. Read-only. |
| [`multichannel-follow-up`](skills/multichannel-follow-up/SKILL.md) | Work the approval inbox and replies on LinkedIn, email and WhatsApp, log call outcomes. Asks for explicit confirmation before anything is sent or any credit is spent. |

They ship inside the Claude Code, Codex and GitHub Copilot CLI plugins below. To install only the skills in any agent that supports them:

```
npx skills add mohamedalani/mimikflow-mcp
```

## Install

### Claude Code (plugin: connector + skills)

```
/plugin marketplace add mohamedalani/mimikflow-mcp
/plugin install mimikflow@mimikflow
```

Then run `/mcp`, pick `plugin:mimikflow:mimikflow` and authenticate. Connector only: `claude mcp add --transport http mimikflow https://mimikflow.com/api/mcp`

### Codex (plugin: connector + skills)

```
codex plugin marketplace add mohamedalani/mimikflow-mcp
codex plugin add mimikflow@mimikflow
codex mcp login mimikflow
```

Connector only: `codex mcp add mimikflow --url https://mimikflow.com/api/mcp` then `codex mcp login mimikflow`.

### Cursor

[Add to Cursor](https://cursor.com/en/install-mcp?name=mimikflow&config=eyJ1cmwiOiJodHRwczovL21pbWlrZmxvdy5jb20vYXBpL21jcCJ9), or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "mimikflow": { "url": "https://mimikflow.com/api/mcp" }
  }
}
```

Cursor opens the OAuth screen on first use. A Cursor plugin manifest is also in [`.cursor-plugin/`](.cursor-plugin/).

### GitHub Copilot CLI (plugin: connector + skills)

```
copilot plugin install mohamedalani/mimikflow-mcp
```

The plugin registers the remote server `https://mimikflow.com/api/mcp` (OAuth 2.1) and the two skills.

### Gemini CLI

```
gemini extensions install https://github.com/mohamedalani/mimikflow-mcp
```

Then run `/mcp auth mimikflow`.

### Claude, ChatGPT and other clients

Add `https://mimikflow.com/api/mcp` as a custom connector. MimikFlow is also in the [ChatGPT apps directory](https://chatgpt.com/plugins/plugin_asdk_app_6a65bf81c31c81918cf1f3d1d5137041) and in the official MCP registry as `com.mimikflow/mcp`. More in [llms-install.md](llms-install.md).

## Requirements

A MimikFlow account: Pro, Pro Plus or Agence plan, or the 14-day free trial (no card). Pricing: https://mimikflow.com

## Repository layout

| Path | Used by |
|---|---|
| `server.json` | Official MCP registry |
| `plugin.json`, `mcp.json` | Portable [Agent Plugins](https://agent-plugins.org) manifest and MCP config (GitHub Copilot CLI, Codex) |
| `.claude-plugin/` | Claude Code marketplace + plugin manifest (plugin root = repo root) |
| `.codex-plugin/plugin.json`, `.agents/plugins/marketplace.json` | Codex plugin and marketplace |
| `skills/` | Agent Skills |
| `.cursor-plugin/`, `plugins/mimikflow/` | Cursor plugin |
| `gemini-extension.json` | Gemini CLI extension |
| `assets/`, `logo*.png`, `logo.svg` | Logos |

## License

The manifests and skills in this repository are MIT licensed (see LICENSE). The MimikFlow service itself is proprietary: https://mimikflow.com/terms
