# Audionotes plugin and remote MCP server

This repository hosts the public plugin manifest and the remote MCP setup guide
for [Audionotes](https://www.audionotes.app). It lets Claude, ChatGPT, Cursor,
Windsurf, VS Code, Codex and other MCP clients search and read your voice
notes, meeting transcripts and summaries. Access is read-only.

- [Claude Plugin Directory](https://claude.ai/customize/plugins/id/ff8c3df8-dc34-474d-8c52-a20bca82646c%40anthropic-plugin-directory)
- [ChatGPT Plugin Directory](https://chatgpt.com/plugins/plugin_asdk_app_6ae5c3e0681c81918bd749194322dceb)
- [Audionotes MCP docs](https://www.audionotes.app/mcp)
- [Audionotes for Claude](https://www.audionotes.app/claude)
- [Audionotes for ChatGPT](https://www.audionotes.app/chatgpt)
- [All integrations](https://www.audionotes.app/integrations)

## Requirements

- An active Audionotes Pro subscription.
- A Claude or ChatGPT account. Free accounts work wherever those platforms
  allow plugins and connectors.

## Capabilities and privacy

- Read-only access over OAuth 2.1 at `https://api.audionotes.app/mcp`. There
  are no static API keys to create or store.
- Notes are read on demand for each query. Your library is never synced in
  bulk.
- The server has no create, edit, delete, record or share actions.
- You can revoke access at any time in Audionotes **Settings > Integrations**.
  Revoking does not remove content an app has already received.

See [Support and troubleshooting](https://www.audionotes.app/support#connected-ai-apps)
and the [Privacy Policy](https://www.audionotes.app/privacypolicy#connected-ai-apps)
for details.

## Setup

The first time a client connects, it opens your browser so you can sign in to
Audionotes and approve read access.

### Claude (web and desktop)

Install Audionotes in one click from the
[Claude Plugin Directory](https://claude.ai/customize/plugins/id/ff8c3df8-dc34-474d-8c52-a20bca82646c%40anthropic-plugin-directory).

### Claude Code

```sh
/plugin install audionotes --marketplace 1811LabsYT/audionotes-claude-plugin
```

On Claude Code older than 2.1.275, add the marketplace first:

```sh
/plugin marketplace add 1811LabsYT/audionotes-claude-plugin
/plugin install audionotes@audionotes
```

The plugin adds the server and the `retrieve-notes` skill, which tells Claude
how to search, read and cite your notes.

### ChatGPT

Install Audionotes in one click from the
[ChatGPT Plugin Directory](https://chatgpt.com/plugins/plugin_asdk_app_6ae5c3e0681c81918bd749194322dceb).

### Remote MCP clients (Cursor, Windsurf, VS Code, Codex)

Point any client that supports remote HTTP MCP servers at:

```text
https://api.audionotes.app/mcp
```

Authentication is OAuth 2.1 in your browser. You do not need to run a local
Node.js or Python server. For example, in Cursor's `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "audionotes": {
      "url": "https://api.audionotes.app/mcp"
    }
  }
}
```

In VS Code's `.vscode/mcp.json`:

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

The [Audionotes MCP docs](https://www.audionotes.app/mcp) have snippets for
every supported client. Clients other than Claude and ChatGPT appear on the
consent page under the name they registered with, marked as unverified.

### Hermes Agent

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

### Agent skill only

To add only the `retrieve-notes` skill to a coding agent that supports
[skills](https://skills.sh):

```sh
npx skills add 1811LabsYT/audionotes-claude-plugin
```

The skill needs the Audionotes server connected as described above.

## Tool reference

| Tool | What it does |
| --- | --- |
| `search_notes` | Searches your notes for relevant passages, with optional date, folder and note-type filters. Returns up to 20 results. |
| `list_notes` | Lists your notes by date, folder or type, 50 per page. Works for notes search has not indexed yet. |
| `list_folders` | Lists your folders and their IDs. |
| `get_note` | Reads a note's title, summary or transcript in bounded pages. |

All four tools are annotated read-only and require the `notes:read` scope.

| Server detail | Value |
| --- | --- |
| URL | `https://api.audionotes.app/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1 with PKCE and dynamic client registration |
| Scope | `notes:read` |

Call the tools one at a time. Each account may have two calls in flight, and
an extra parallel call returns `RATE_LIMITED` with `retryAfterSeconds`.

## Example prompts

- "What did we decide about pricing in last week's call?"
- "Summarize my notes from the Berlin trip folder."
- "Find the lecture where we covered photosynthesis and quote the definition."
- "List the meetings I recorded this month."

## Your data

- Search queries are processed by Audionotes' search service.
- Note content that matches your request is sent to the AI app you connect,
  and from there to its model provider. Your notes may contain private
  information, so connect only if that is acceptable to you.
- Search results can be incomplete. Listing and reading notes do not depend on
  search.
- Summaries are generated by Audionotes and are labeled separately from source
  transcripts.

The [plugin README](plugins/audionotes/README.md) has more detail about the
Claude plugin.

## Support

- Support and troubleshooting: <https://www.audionotes.app/support#connected-ai-apps>
- Email: <hello@audionotes.app>

## License

The plugin files are released under the [MIT License](LICENSE). The Audionotes
name and logo are trademarks of Audionotes and are not licensed under it.
