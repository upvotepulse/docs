> **This is the official UpvotePulse docs and public resources repository.** The UpvotePulse product source is closed and is not published here.

# UpvotePulse: Read-Only Reddit Public Data API, Webhooks, Private Atom & MCP

[UpvotePulse](https://upvotepulse.com/) (`upvotepulse.com`) provides a strictly read-only HTTP REST API, signed webhook alerts, private Atom 1.0 feeds, and a hosted Streamable HTTP MCP server (`com.upvotepulse/mcp`) for public Reddit posts, nested comment trees, keyword searches, and author snapshots.

Built for developer, research, and monitoring teams migrating off retired public Reddit `.rss` feeds (retired November 13, 2026) and planning ahead of the March 2027 public Data API cutoff.

## Live Capabilities

- **REST API (`/v1/reddit/*`)**: Six synchronous read-only GET endpoints covering subreddit listings, global or scoped search, single post lookup, nested comment trees, author metadata snapshots, and author submissions/comments, plus `/v1/account` for live credit balance, QPS tier, and daily usage.
- **Delivered-Page Billing (`2026-12-v2`)**: `$1.00 = 100,000` non-expiring PAYG credits (`$10` Starter, `$50` Builder `+10%`, `$250` Scale `+15%`), recurring cardless Free Developer tier (`12,500` credits and `50` requests per UTC month), exact `50%` warm-cache discount, and `$0` on `4xx`/`5xx`/`202`/`stale` errors, verified zero-cost empties, and earned `1:20` Fair Empty responses (up to `50/day`).
- **Managed Reddit Monitors (L2)**: Feed (`$19/mo` or `$190/yr`), Signal (`$49/mo` or `$490/yr`), and Desk (`$99/mo` or `$990/yr`) plans open under a 30-seat launch cap with deduplicated polling, private Atom 1.0 feeds (`/feeds/atom/{token}.xml`), Slack/Discord/Telegram chat delivery, HMAC-SHA256 signed webhooks, dead-letter replay, and 90-day `monitor_events` archive.
- **Hosted Streamable HTTP MCP (`https://upvotepulse.com/mcp`)**: Seven typed read-only tools authenticated via `UPVOTEPULSE_API_KEY` Bearer token and sharing the account credit wallet.
- **Accountless `x402` Settlement**: Optional Base Mainnet USDC pay-per-request on the six REST GET endpoints (`$0.005` standard / `$0.006` comments; `$0` settled on errors and empty responses).

## Key Pages

| Page | URL |
| --- | --- |
| Home | <https://upvotepulse.com/> |
| RSS & `.json` Migration Checker | <https://upvotepulse.com/tools/rss-migration-checker/> |
| REST API Docs | <https://upvotepulse.com/docs/> |
| Hosted MCP Setup Guide | <https://upvotepulse.com/mcp/> |
| Pricing & Monitor Plans | <https://upvotepulse.com/pricing/> |
| Live Status & Synthetic Probes | <https://upvotepulse.com/status/> |
| About & Read-Only Principles | <https://upvotepulse.com/about/> |
| Terms of Service | <https://upvotepulse.com/terms/> |
| Privacy Policy | <https://upvotepulse.com/privacy/> |

## Comparisons & Migration Guides

- [All Migration Guides](https://upvotepulse.com/guides/)
- [Reddit RSS Shutdown 2026 Guide](https://upvotepulse.com/guides/reddit-rss-shutdown-2026/)
- [Reddit RSS to Private Atom 1.0](https://upvotepulse.com/guides/reddit-rss-to-private-atom/)
- [Reddit RSS to Slack, Discord & Webhooks](https://upvotepulse.com/guides/reddit-rss-to-slack-discord-webhook/)
- [Migrate PRAW & old.reddit .json (2027)](https://upvotepulse.com/guides/migrate-praw-and-reddit-json-2027/)
- [n8n Reddit Monitoring (MCP & Webhooks)](https://upvotepulse.com/guides/n8n-reddit-monitoring-mcp-webhook/)
- [Reddit API x402 Agent Payments](https://upvotepulse.com/guides/reddit-x402-agent-payments/)
- [All Comparisons](https://upvotepulse.com/compare/)
- [vs Official Reddit Data API](https://upvotepulse.com/compare/reddit-official-api/)
- [GummySearch Alternative](https://upvotepulse.com/compare/gummysearch-alternative/)
- [vs Apify Store Actors](https://upvotepulse.com/compare/apify/)
- [vs ScrapeCreators](https://upvotepulse.com/compare/scrapecreators/)
- [F5Bot Alternative](https://upvotepulse.com/compare/f5bot/)
- [Syften Alternative](https://upvotepulse.com/compare/syften/)
- [Octolens Alternative](https://upvotepulse.com/compare/octolens/)

## Official SDKs, MCP & Workflow Repositories

- **Official MCP Registry**: `io.github.upvotepulse/upvotepulse-mcp` ([status](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.upvotepulse%2Fupvotepulse-mcp/versions/0.1.0)) · [GitHub](https://github.com/upvotepulse/upvotepulse-mcp) (includes `reddit-rss-migration` & `reddit-thread-research` Agent Skills)
- **Go SDK (`pkg.go.dev`)**: [`github.com/upvotepulse/upvotepulse-go@v0.1.0`](https://pkg.go.dev/github.com/upvotepulse/upvotepulse-go@v0.1.0) · [GitHub](https://github.com/upvotepulse/upvotepulse-go)
- **Python SDK & Colab Notebook**: [`upvotepulse/upvotepulse-python`](https://github.com/upvotepulse/upvotepulse-python) · [Open in Colab](https://colab.research.google.com/github/upvotepulse/upvotepulse-python/blob/main/notebooks/reddit_rss_migration_and_monitoring.ipynb)
- **TypeScript / JS SDK (`jsr.json`)**: [`upvotepulse/upvotepulse-js`](https://github.com/upvotepulse/upvotepulse-js)
- **n8n Community Node & Templates**: [`upvotepulse/n8n-nodes-upvotepulse`](https://github.com/upvotepulse/n8n-nodes-upvotepulse)
- **Dify Tool Plugin**: [`upvotepulse/dify-plugin-upvotepulse`](https://github.com/upvotepulse/dify-plugin-upvotepulse) (6 read-only Reddit tools via `UPVOTEPULSE_API_KEY`)
- **RSS & Data API Migration Examples**: [`upvotepulse/reddit-rss-migration-examples`](https://github.com/upvotepulse/reddit-rss-migration-examples) (private Atom OPML generator, Node/Python HMAC webhook receivers, PRAW/`.json` migration script, MCP client configs, and n8n workflow)

## Community Directory Listings

- [MobileFirstLLC / social-media-hacker-list (`#reddit`)](https://github.com/MobileFirstLLC/social-media-hacker-list#reddit)

## Docs & Machine-Readable Specs in This Repository

- [`openapi.json`](./openapi.json) — Live OpenAPI 3.1.0 contract synced from `https://upvotepulse.com/openapi.json`.
- [`mcp/server-card.json`](./mcp/server-card.json) — Live Streamable HTTP MCP server card (`status: "active"`, 7 tools).
- [`llms.txt`](./llms.txt) — Concise Markdown documentation index synced from `https://upvotepulse.com/llms.txt`.
- [`docs/api.md`](./docs/api.md) — REST endpoints, curl examples, and HMAC-SHA256 webhook verification.
- [`docs/mcp.md`](./docs/mcp.md) — Hosted Streamable HTTP MCP client configs and exact tool catalog.
- [`docs/methodology.md`](./docs/methodology.md) — Read-only scope, `2026-12-v2` billing semantics, retention, and non-affiliation disclosure.
- [`articles/`](./articles/README.md) — Concise summaries of UpvotePulse migration guides linking to canonical originals on `upvotepulse.com`.

## Scope & Non-Affiliation

UpvotePulse is strictly read-only for public Reddit data. Vote manipulation, boosting, posting, commenting, messaging, account automation, and private-subreddit access are permanently out of scope.

UpvotePulse is an independent read-only data service unaffiliated with Reddit, Inc.

Contact: `support@upvotepulse.com` · Security: `security@upvotepulse.com`

## License

Documentation text and specifications in this repository are licensed under [CC BY 4.0](./LICENSE) with attribution and a link back to <https://upvotepulse.com/>. The UpvotePulse service and its private source code are excluded from this license.
