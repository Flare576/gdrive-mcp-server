# gdrive-mcp-server

Google Drive MCP server for OpenCode. Forked from [`modelcontextprotocol/servers-archived`](https://github.com/modelcontextprotocol/servers-archived/tree/main/src/gdrive) (archived May 2025).

## What's fixed

The original server had a bug where `new google.auth.OAuth2()` was called without `client_id` and `client_secret`, so the Google auth library had no way to use the `refresh_token` to get new access tokens. Tokens expired after 1 hour with no auto-refresh.

Fix: Read `client_id` and `client_secret` from the OAuth keys file when initializing the OAuth2 client, enabling automatic token refresh.

## Setup

### 1. Build

```bash
npm install && npm run build
```

### 2. Authenticate (one-time)

```bash
GDRIVE_OAUTH_PATH=~/.config/opencode/gdrive-oauth.keys.json node dist/index.js auth
```

### 3. Add to opencode.jsonc

```jsonc
"gdrive": {
  "type": "local",
  "command": ["node", "/Users/flare576/Projects/Personal/gdrive-mcp-server/dist/index.js"],
  "enabled": true,
  "environment": {
    "GDRIVE_OAUTH_PATH": "/Users/flare576/.config/opencode/gdrive-oauth.keys.json",
    "GDRIVE_CREDENTIALS_PATH": "/Users/flare576/.gdrive-server-credentials.json"
  }
}
```

## Tools

- **search** — Full-text search across Drive. Returns file names and MIME types.

## Resources

- **`gdrive:///{fileId}`** — Read any file. Google Workspace files auto-converted:
  - Docs → Markdown
  - Sheets → CSV
  - Presentations → plain text
  - Drawings → PNG
