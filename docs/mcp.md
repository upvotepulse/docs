# UpvotePulse Hosted MCP Server (`com.upvotepulse/mcp`)

Canonical setup guide: <https://upvotepulse.com/mcp/>
Live server card: [`../mcp/server-card.json`](../mcp/server-card.json) · <https://upvotepulse.com/.well-known/mcp/server-card.json>

## Transport & Authentication

- **Transport**: Streamable HTTP
- **Primary Endpoint**: `https://upvotepulse.com/mcp`
- **Alternate Endpoint**: `https://upvotepulse.com/api/mcp`
- **Authentication**: `Authorization: Bearer ${UPVOTEPULSE_API_KEY}`
- **Unauthenticated discovery**: `initialize` and `tools/list` respond without a token; tool calls require a valid API key and share the account credit wallet.
- **Scopes**: The six Reddit read tools require `mcp:invoke` and `reddit:read`. `list_monitor_events` requires `mcp:invoke` and an active Signal or Desk Monitor plan.

## Seven Typed Read-Only Tools

| Tool Name | Mapped Endpoint | Parameters Summary | Required Scopes |
| --- | --- | --- | --- |
| `get_subreddit_posts` | `GET /v1/reddit/subreddit/posts` | `subreddit`, `sort?`, `time?`, `limit?`, `after?` | `mcp:invoke`, `reddit:read` |
| `get_post` | `GET /v1/reddit/post` | `id \| url` | `mcp:invoke`, `reddit:read` |
| `get_post_comments` | `GET /v1/reddit/post/comments` | `id`, `sort?`, `depth?`, `limit?` | `mcp:invoke`, `reddit:read` |
| `search_reddit_posts` | `GET /v1/reddit/search` | `q`, `subreddit?`, `sort?`, `time?`, `limit?`, `after?` | `mcp:invoke`, `reddit:read` |
| `get_user_overview` | `GET /v1/reddit/user/overview` | `username` | `mcp:invoke`, `reddit:read` |
| `get_user_posts` | `GET /v1/reddit/user/posts` | `username`, `type?`, `sort?`, `limit?`, `after?` | `mcp:invoke`, `reddit:read` |
| `list_monitor_events` | `GET /v1/reddit/monitors/events` | `monitor_id?`, `since?`, `limit?`, `cursor?` (REST endpoint also accepts `format?`: `json \| jsonl \| csv` for Desk archive export) | `mcp:invoke` (+ Signal or Desk plan) |

## Client Configuration Examples

Keep your `UPVOTEPULSE_API_KEY` inside environment variables or your client's secret store. Avoid committing plaintext API keys to version control.

### Cursor / Windsurf (`mcp.json`)

```json
{
  "mcpServers": {
    "upvotepulse": {
      "url": "https://upvotepulse.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:UPVOTEPULSE_API_KEY}"
      }
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http upvotepulse https://upvotepulse.com/mcp \
  --header "Authorization: Bearer ${UPVOTEPULSE_API_KEY}"
```

### Claude Desktop (remote HTTP via `mcp-remote`)

```json
{
  "mcpServers": {
    "upvotepulse": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://upvotepulse.com/mcp",
        "--header",
        "Authorization:${UPVOTEPULSE_AUTH_HEADER}"
      ],
      "env": {
        "UPVOTEPULSE_AUTH_HEADER": "Bearer up_your_key_here"
      }
    }
  }
}
```

### Verify Tool Discovery (`curl`)

```bash
curl -sS -X POST https://upvotepulse.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

UpvotePulse is an independent read-only data service unaffiliated with Reddit, Inc.
