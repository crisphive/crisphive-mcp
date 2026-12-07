# Installing the Crisphive MCP server (guide for AI agents)

This file is for AI coding agents such as Cline that set up MCP servers on a
user's behalf. Follow the steps in order.

## What you are installing

Crisphive is a **hosted remote MCP server**. There is nothing to clone, build
or run for the recommended setup: you add one URL to the MCP settings.

- Server URL: `https://api.crisphive.com/mcp`
- Transport: Streamable HTTP
- Auth: a Crisphive API key sent as a bearer token (or OAuth 2.1, see below)

Do **not** clone this repository or run `npm install` to set up the server.
This repository only holds documentation, the registry manifest and an
optional local stdio package.

## Step 1: Ask the user for an API key

Ask the user for a Crisphive API key. Never invent one, and never print a key
the user has shared back into the chat.

- `chsk_test_…` = sandbox key. It only touches isolated test data. Recommend
  this one for a first setup.
- `chsk_live_…` = production key. It reads and writes the business's real
  schedule.

If the user has no key: they create one at https://crisphive.com, signed in
as the business owner, under **Developers → API keys**. Keys are free, and a
sandbox key is enough to try every tool.

## Step 2: Add the server to the MCP settings

Add this entry to `cline_mcp_settings.json`, keeping any servers already in
the file. Replace `chsk_test_YOUR_KEY` with the user's key.

Where the file is (do not search the whole disk for it):

- Current Cline versions: `~/.cline/data/settings/cline_mcp_settings.json`
  (on Windows: `%USERPROFILE%\.cline\data\settings\cline_mcp_settings.json`)
- Older Cline versions in VS Code, under the editor's `globalStorage`:
  - macOS: `~/Library/Application Support/Code/User/globalStorage/saoudrizwan.claude-dev/settings/cline_mcp_settings.json`
  - Windows: `%APPDATA%\Code\User\globalStorage\saoudrizwan.claude-dev\settings\cline_mcp_settings.json`
  - Linux: `~/.config/Code/User/globalStorage/saoudrizwan.claude-dev/settings/cline_mcp_settings.json`
- If neither exists, open it from Cline: **MCP Servers → Configure →
  Configure MCP Servers**.

```json
{
  "mcpServers": {
    "crisphive": {
      "type": "streamableHttp",
      "url": "https://api.crisphive.com/mcp",
      "headers": {
        "Authorization": "Bearer chsk_test_YOUR_KEY"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Notes:

- `"type": "streamableHttp"` is required. Without it, Cline treats a `url`
  entry as an SSE server, and the connection fails.
- Keep `autoApprove` empty. Several tools write to the schedule (create,
  confirm, commit, delete), and the user should approve those calls.
- The server name must be `crisphive`.

## Step 3: Verify the connection

1. Check that the server shows as connected with a tool list (about 67 tools,
   for example `listJobTypes`, `listCustomers`, `createJobRequest`).
2. Call the read-only tool `listJobTypes` with no arguments.
3. Success looks like `{"error_code":0,"message":"Success","data":[...]}`.
   Every tool returns this envelope: `error_code` is `0` on success and a
   stable string on failure.

Then suggest a first prompt to the user, for example:
"Outline my day tomorrow and flag anything at risk."

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `API_KEY_INVALID` (401) | Key mistyped, revoked, or created on a different Crisphive environment. A key from a staging dashboard does not work on `api.crisphive.com`. | Ask the user to copy the key again from crisphive.com → Developers → API keys, or to create a new one. |
| `API_KEY_EXPIRED` (401) | Keys have a fixed lifetime (30 days by default, up to 365). | Ask the user to create a new key and replace it in the settings. |
| Server will not connect | The client does not support Streamable HTTP. | Use the local stdio option below. |

## Alternative: local stdio server (npm)

Only if remote servers do not work in this client. The package
`@crisphive/mcp` runs a thin local server with the same tools; each call is
an HTTPS request to the Crisphive API. It needs Node.js 18 or later.

```json
{
  "mcpServers": {
    "crisphive": {
      "command": "npx",
      "args": ["-y", "@crisphive/mcp"],
      "env": {
        "CRISPHIVE_API_KEY": "chsk_test_YOUR_KEY"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

`CRISPHIVE_BASE_URL` is optional and defaults to `https://api.crisphive.com`.

## Alternative: OAuth (no key)

Clients that support MCP OAuth 2.1 can connect to
`https://api.crisphive.com/mcp` without the `headers` block. The client
discovers the authorization server, registers itself and opens a consent
screen where the business owner signs in. Use the API-key setup above if the
client does not support MCP OAuth.

## More

- MCP docs: https://docs.crisphive.com/mcp
- Tool reference: [docs/tools.md](docs/tools.md)
- Support: support@crisphive.com
