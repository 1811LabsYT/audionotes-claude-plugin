<p align="center">
  <a href="https://www.audionotes.app">
    <img src="plugins/audionotes/assets/logo.svg" alt="Audionotes logo" width="88" height="88">
  </a>
</p>

<h1 align="center">Audionotes for Claude, ChatGPT and MCP</h1>

<p align="center">
  Search and read your voice notes, meeting transcripts and summaries from the AI tools you already use.<br>
  This repository hosts the public plugin manifest and the remote MCP setup guide.
</p>

<p align="center">
  <a href="https://claude.ai/customize/plugins/id/ff8c3df8-dc34-474d-8c52-a20bca82646c%40anthropic-plugin-directory"><img alt="Claude Plugin Directory" src="https://img.shields.io/badge/Claude-Plugin_Directory-D97757?style=for-the-badge&logo=claude&logoColor=white"></a>
  <a href="https://chatgpt.com/plugins/plugin_asdk_app_6ae5c3e0681c81918bd749194322dceb"><img alt="ChatGPT Plugin Directory" src="https://img.shields.io/badge/ChatGPT-Plugin_Directory-10A37F?style=for-the-badge"></a>
  <a href="https://www.audionotes.app/mcp"><img alt="Remote MCP server" src="https://img.shields.io/badge/MCP-Remote_server-FF4D00?style=for-the-badge"></a>
</p>

<p align="center">
  <img alt="Read-only" src="https://img.shields.io/badge/access-read_only-2ea44f">
  <img alt="OAuth 2.1" src="https://img.shields.io/badge/auth-OAuth_2.1-blue">
  <img alt="Audionotes Pro" src="https://img.shields.io/badge/plan-Audionotes_Pro-FF4D00">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-lightgrey"></a>
</p>

<p align="center">
  <a href="https://www.audionotes.app/mcp">MCP docs</a> ·
  <a href="https://www.audionotes.app/claude">Audionotes for Claude</a> ·
  <a href="https://www.audionotes.app/chatgpt">Audionotes for ChatGPT</a> ·
  <a href="https://www.audionotes.app/integrations">All integrations</a>
</p>

---

## Contents

- [Requirements](#requirements)
- [Quick setup](#quick-setup)
- [Capabilities and privacy](#capabilities-and-privacy)
- [Tool reference](#tool-reference)
- [Example prompts](#example-prompts)
- [Support](#support)

## Requirements

> [!IMPORTANT]
> Connecting requires an active **Audionotes Pro** subscription.

Free Claude and free ChatGPT accounts work, wherever those platforms allow
plugins and connectors.

## Quick setup

The first time a client connects, it opens your browser so you can sign in to
Audionotes and approve read access.

| Client | How to install |
| --- | --- |
| **Claude** (web and desktop) | One click from the [Claude Plugin Directory](https://claude.ai/customize/plugins/id/ff8c3df8-dc34-474d-8c52-a20bca82646c%40anthropic-plugin-directory) |
| **ChatGPT** | One click from the [ChatGPT Plugin Directory](https://chatgpt.com/plugins/plugin_asdk_app_6ae5c3e0681c81918bd749194322dceb) |
| **Claude Code** | The `/plugin install` command below |
| **Cursor, Windsurf, VS Code, Codex** | Add the remote server URL below |

### Claude Code

```sh
/plugin install audionotes --marketplace 1811LabsYT/audionotes-claude-plugin
```

The plugin adds the server and the `retrieve-notes` skill, which tells Claude
how to search, read and cite your notes.

<details>
<summary>Using Claude Code older than 2.1.275?</summary>

Add the marketplace first, then install:

```sh
/plugin marketplace add 1811LabsYT/audionotes-claude-plugin
/plugin install audionotes@audionotes
```

</details>

### Remote MCP clients

Point any client that supports remote HTTP MCP servers at:

```text
https://api.audionotes.app/mcp
```

Sign-in is OAuth 2.1 in your browser. There is no local Node.js or Python
server to run and no API key to paste.

<details>
<summary>Cursor: <code>~/.cursor/mcp.json</code></summary>

```json
{
  "mcpServers": {
    "audionotes": {
      "url": "https://api.audionotes.app/mcp"
    }
  }
}
```

</details>

<details>
<summary>VS Code: <code>.vscode/mcp.json</code></summary>

```json
{
  "servers": {
    "audionotes": {
      "type": "http",
      "url": "https://api.audionotes.app/mcp"
    }
  }
}
```

</details>

Snippets for Windsurf, Codex and other clients are in the
[Audionotes MCP docs](https://www.audionotes.app/mcp). Clients other than
Claude and ChatGPT appear on the consent page under the name they registered
with, marked as unverified.

<details>
<summary>Hermes Agent</summary>

Install the plugin from the Hermes plugin catalog. You need Hermes Agent
0.21.6 or newer, and Node.js 20.18.1 or newer with `npx` on your `PATH`:

```sh
hermes plugins install audionotes
hermes plugins enable audionotes
```

Sign-in runs the pinned `mcp-remote@0.1.49` through `npx` and stores OAuth
tokens under `~/.mcp-auth`. If the tools don't appear after you sign in, run
`/reload-mcp`. The package lives in
[audionotes-hermes-plugin](https://github.com/1811LabsYT/audionotes-hermes-plugin).

To connect without the plugin or Node.js (tools only, no skill):

```sh
hermes mcp add audionotes --url https://api.audionotes.app/mcp --auth oauth
```

</details>

<details>
<summary>Agent skill only</summary>

To add only the `retrieve-notes` skill to a coding agent that supports
[skills](https://skills.sh):

```sh
npx skills add 1811LabsYT/audionotes-claude-plugin
```

The skill needs the Audionotes server connected as described above.

</details>

## Capabilities and privacy

- **Read-only.** The server has no create, edit, delete, record or share
  actions.
- **OAuth 2.1, no static keys.** You sign in through your browser at
  `https://api.audionotes.app/mcp`.
- **On demand.** Notes are read for each query. Your library is never synced
  in bulk.
- **Revocable.** Remove access at any time in Audionotes
  **Settings > Integrations**.

> [!NOTE]
> Note content that matches your request is sent to the AI app you connect,
> and from there to its model provider. Revoking access does not remove
> content an app has already received.

Read more in [Support and troubleshooting](https://www.audionotes.app/support#connected-ai-apps)
and the [Privacy Policy](https://www.audionotes.app/privacypolicy#connected-ai-apps).

## Tool reference

| Tool | What it does |
| --- | --- |
| `search_notes` | Searches your notes for relevant passages, with optional date, folder and note-type filters. Returns up to 20 results. |
| `list_notes` | Lists your notes by date, folder or type, 50 per page. Works for notes search has not indexed yet. |
| `list_folders` | Lists your folders and their IDs. |
| `get_note` | Reads a note's title, summary or transcript in bounded pages. |

All four tools are annotated read-only and require the `notes:read` scope.

<details>
<summary>Server details</summary>

| Detail | Value |
| --- | --- |
| URL | `https://api.audionotes.app/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1 with PKCE and dynamic client registration |
| Scope | `notes:read` |
| Concurrency | Two calls in flight per account. An extra parallel call returns `RATE_LIMITED` with `retryAfterSeconds`. |

Search results can be incomplete. Listing and reading notes do not depend on
search. Summaries are generated by Audionotes and labeled separately from
source transcripts.

</details>

## Example prompts

```text
What did we decide about pricing in last week's call?
Summarize my notes from the Berlin trip folder.
Find the lecture where we covered photosynthesis and quote the definition.
List the meetings I recorded this month.
```

## Support

- [Support and troubleshooting](https://www.audionotes.app/support#connected-ai-apps)
- Email [hello@audionotes.app](mailto:hello@audionotes.app)
- The [plugin README](plugins/audionotes/README.md) covers the Claude plugin
  in more detail.

## License

The plugin files are released under the [MIT License](LICENSE). The Audionotes
name and logo are trademarks of Audionotes and are not licensed under it.
