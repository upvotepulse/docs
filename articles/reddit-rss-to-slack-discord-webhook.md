# Reddit RSS to Slack, Discord, Telegram & Signed Webhook Alerts

Originally published at <https://upvotepulse.com/guides/reddit-rss-to-slack-discord-webhook/> (verified `2026-12-28`).

## Summary

Teams that previously piped public Reddit `.rss` feeds into Slack bots, Discord channels, Telegram chats, or custom ingest endpoints can transition to deduplicated monitor rules with deterministic keyword filters (`include_keywords`, `min_comments`, `author_filter`) and verifiable outbound webhooks.

Feed (`$19/mo`) supports 1 chat destination alongside private Atom 1.0. Signal (`$49/mo` or `$490/yr`) and Desk (`$99/mo` or `$990/yr`) add HMAC-SHA256 signed HTTPS webhooks with DNS-pinned SSRF egress protection, 5 or 15 chat destinations, dry-run rule previews (`POST /v1/reddit/monitors/preview`, 10/day included), delivery attempt logs (`GET /v1/reddit/monitors/deliveries`), and atomic dead-letter replays (`POST /v1/reddit/monitors/deliveries/{id}/replay` with `expected_replay_count`).

## Key Headers & Verification

- `X-UpvotePulse-Timestamp`: Unix epoch seconds (reject deliveries outside 300s).
- `X-UpvotePulse-Signature`: `t=<unix_sec>,v1=<hex>` computed via HMAC-SHA256 over `${timestamp}.${rawBody}`.
- `X-UpvotePulse-Event-Id` & `X-UpvotePulse-Delivery-Id`: Stable IDs for idempotent downstream deduplication.

## Read the Full Guide

[Reddit RSS to Slack, Discord & Webhook Alerts on UpvotePulse ->](https://upvotepulse.com/guides/reddit-rss-to-slack-discord-webhook/)
