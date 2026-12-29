# UpvotePulse Methodology, Billing & Data Handling

Canonical pages: [About](https://upvotepulse.com/about/) · [Pricing](https://upvotepulse.com/pricing/) · [Terms](https://upvotepulse.com/terms/) · [Privacy](https://upvotepulse.com/privacy/) · [Live Pricing JSON](https://upvotepulse.com/api/pricing)

Last synced: `2026-12-29`

## 1. Strictly Read-Only Scope

UpvotePulse accesses publicly visible Reddit posts, nested comment trees, keyword search results, and public author metadata snapshots only.

Permanently out of scope:
- Vote buying, boosting, or upvoting
- Posting, commenting, or direct messaging
- Account automation or credentialed Reddit sessions
- Private or restricted subreddit access
- Moderator write actions

## 2. Delivered-Page Tariff (`2026-12-v2`)

Base conversion: **`$1.00 = 100,000` non-expiring credits**.

| Tier / Endpoint Group | Credit Cost (Cold) | Warm Cache (`50%` Off) | Notes |
| --- | --- | --- | --- |
| Subreddit listings (`limit <= 25` / `26..100`) | `250 cr` / `350 cr` | `125 cr` / `175 cr` | `$0.0025` / `$0.0035` per delivered page |
| Keyword search (`limit <= 25`) | `300 cr` | `150 cr` | `$0.0030` per delivered page |
| Post comments (`limit <= 25` / `26..100`) | `400 cr` / `450 cr` | `200 cr` / `225 cr` | `$0.0040` / `$0.0045` per delivered page |
| Single post & user overview | `250 cr` | `125 cr` | `$0.0025` per lookup |
| Author posts/comments (`limit <= 25` / `26..100`) | `250 cr` / `350 cr` | `125 cr` / `175 cr` | Matches listing bands |

### Error & Empty Billing Rules

- `4xx`, `5xx`, `202`, and `stale` responses are billed **`0` credits**.
- Verified zero-cost empties and earned `1:20` Fair Empty responses (up to `50/day`) are billed **`0` credits**.
- Warm-cache hits receive an exact **`50%` discount**.
- Optional accountless `x402` Base Mainnet USDC applies to the six read-only REST GET endpoints (`$0.005` standard / `$0.006` comments; `$0` settled on errors and empty responses).

## 3. Credit Packs, Free Tier & Managed Monitors

- **Free Developer tier**: `$0`, no card required, recurring `12,500` credits and `50` requests per UTC month (`limit <= 25`, cache-first, `1 QPS / 1 conc`, global daily safety cap).
- **Non-expiring PAYG packs**: `$10` Starter (`1.00M` cr), `$50` Builder (`5.50M` cr, `+10%`), `$250` Scale (`28.75M` cr, `+15%`).
- **Managed Reddit Monitors (L2, 30-seat launch cap)**: Feed (`$19/mo` or `$190/yr`, `5` polling slots), Signal (`$49/mo` or `$490/yr`, `15` polling slots, HMAC webhooks), Desk (`$99/mo` or `$990/yr`, `30` polling slots, CSV/JSONL export).

## 4. Security & Retention

- External traffic runs over HTTPS/TLS.
- API keys are stored as SHA-256 digests.
- Monitor destination secrets are encrypted with AES-256-GCM using per-rule associated data.
- Outbound webhook egress enforces HTTPS-only DNS-pinned SSRF protection blocking private, loopback, link-local, metadata, redirect, oversized, and compressed responses.
- Passive tenant-isolated `reddit_public_archive` and `monitor_events` records enforce a strict **90-day retention** policy with cleanup and tombstone support.

## 5. Non-Affiliation Notice

UpvotePulse is an independent read-only data service unaffiliated with Reddit, Inc.
