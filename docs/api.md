# UpvotePulse REST API Reference & Examples

Base URL: `https://upvotepulse.com`
Canonical docs: <https://upvotepulse.com/docs/>
OpenAPI 3.1 spec: [`../openapi.json`](../openapi.json) · <https://upvotepulse.com/openapi.json>

## Authentication

Pass an API key generated in the UpvotePulse console via the `Authorization` header (environment variable `UPVOTEPULSE_API_KEY`, prefix `up_`):

```bash
export UPVOTEPULSE_API_KEY="up_your_key_here"
```

All six read-only Reddit GET endpoints also accept optional accountless `x402` Base Mainnet USDC payments (`$0.005` standard / `$0.006` comments; `$0` settled on errors and empty responses).

## Read-Only Endpoints (`curl`)

### 1. List Subreddit Posts

`GET /v1/reddit/subreddit/posts` — parameters: `subreddit` (required), `sort` (`hot` | `new` | `top` | `rising`, default `new`), `time` (`hour` | `day` | `week` | `month` | `year` | `all`, default `day`), `limit` (`1..100`, default `25`), `after` (cursor).

```bash
curl -sS "https://upvotepulse.com/v1/reddit/subreddit/posts?subreddit=saas&sort=new&limit=25" \
  -H "Authorization: Bearer ${UPVOTEPULSE_API_KEY}"
```

### 2. Search Public Posts

`GET /v1/reddit/search` — parameters: `q` (required, max `256` chars), `subreddit`, `sort` (`relevance` | `new` | `top` | `comments`, default `new`), `time` (`hour` | `day` | `week` | `month` | `year` | `all`, default `week`), `limit` (`1..25`, default `25`), `after`.

```bash
curl -sS "https://upvotepulse.com/v1/reddit/search?q=reddit+rss&subreddit=selfhosted&sort=new&limit=25" \
  -H "Authorization: Bearer ${UPVOTEPULSE_API_KEY}"
```

### 3. Fetch a Single Post

`GET /v1/reddit/post` — parameters: `id` or `url` (provide one).

```bash
curl -sS "https://upvotepulse.com/v1/reddit/post?id=1abc23d" \
  -H "Authorization: Bearer ${UPVOTEPULSE_API_KEY}"
```

### 4. Fetch Nested Comment Tree

`GET /v1/reddit/post/comments` — parameters: `id` (required), `sort` (`best` | `top` | `new` | `controversial`, default `top`), `depth` (`1..8`, default `4`), `limit` (`1..100`, default `25`).

```bash
curl -sS "https://upvotepulse.com/v1/reddit/post/comments?id=1abc23d&sort=top&depth=4&limit=25" \
  -H "Authorization: Bearer ${UPVOTEPULSE_API_KEY}"
```

### 5. Fetch Author Profile Snapshot

`GET /v1/reddit/user/overview` — parameter: `username` (required).

```bash
curl -sS "https://upvotepulse.com/v1/reddit/user/overview?username=spez" \
  -H "Authorization: Bearer ${UPVOTEPULSE_API_KEY}"
```

### 6. List Author Posts or Comments

`GET /v1/reddit/user/posts` — parameters: `username` (required), `type` (`submitted` | `comments` | `overview`, default `submitted`), `sort` (`new` | `top`, default `new`), `limit` (`1..100`, default `25`), `after`.

```bash
curl -sS "https://upvotepulse.com/v1/reddit/user/posts?username=spez&type=submitted&sort=new&limit=25" \
  -H "Authorization: Bearer ${UPVOTEPULSE_API_KEY}"
```

### 7. Inspect Account Balance & Quota

`GET /v1/account` — returns authenticated credit balance, Free Developer allowance, active QPS tier, and daily usage.

```bash
curl -sS "https://upvotepulse.com/v1/account" \
  -H "Authorization: Bearer ${UPVOTEPULSE_API_KEY}"
```

## Monitor Endpoints & Private Atom Feeds

Managed Monitor rules (Feed `$19/mo`, Signal `$49/mo`, Desk `$99/mo`) expose:

- `GET / POST /v1/reddit/monitors` and `GET / PATCH / DELETE /v1/reddit/monitors/{id}`
- `POST /v1/reddit/monitors/preview` (cache-first dry-run preview; `10/day` included on Signal and Desk)
- `GET /v1/reddit/monitors/events` (paginated JSON `limit <= 100`, or Desk CSV/JSONL export `limit <= 5000`)
- `GET /v1/reddit/monitors/deliveries` and `POST /v1/reddit/monitors/deliveries/{id}/replay`
- `GET /feeds/atom/{token}.xml` (private RFC 4287 Atom 1.0 feed for RSS readers)

## Webhook Signature Verification (HMAC-SHA256)

Outbound webhooks on Signal and Desk include four headers:

| Header | Format | Purpose |
| --- | --- | --- |
| `X-UpvotePulse-Timestamp` | Unix epoch seconds | Reject deliveries outside a `300`-second window |
| `X-UpvotePulse-Signature` | `t=<unix_sec>,v1=<64-char hex>` | HMAC-SHA256 of `"${timestamp}.${rawBody}"` |
| `X-UpvotePulse-Event-Id` | `evt_...` | Stable matched-event ID for deduplication |
| `X-UpvotePulse-Delivery-Id` | `dlv_...` | Shared across retries and manual replays |

### Node.js / TypeScript Verification

```ts
import crypto from 'node:crypto';

const TOLERANCE_SECONDS = 300;

export function verifyUpvotePulseWebhook(input: {
  secret: string;
  rawBody: string;
  timestampHeader: string | null;
  signatureHeader: string | null;
}): boolean {
  if (!input.timestampHeader || !input.signatureHeader) return false;
  const ts = Number(input.timestampHeader);
  if (!Number.isInteger(ts)) return false;
  if (Math.abs(Math.floor(Date.now() / 1000) - ts) > TOLERANCE_SECONDS) {
    return false;
  }

  const parts = Object.fromEntries(
    input.signatureHeader.split(',').map((kv) => kv.split('=', 2)),
  );
  if (parts.t !== String(ts) || !parts.v1) return false;

  const expected = crypto
    .createHmac('sha256', input.secret)
    .update(`${ts}.${input.rawBody}`, 'utf8')
    .digest('hex');

  const actualBuf = Buffer.from(parts.v1.toLowerCase(), 'utf8');
  const expectedBuf = Buffer.from(expected, 'utf8');
  if (actualBuf.byteLength !== expectedBuf.byteLength) return false;
  return crypto.timingSafeEqual(actualBuf, expectedBuf);
}
```

### Python Verification

```python
import hashlib
import hmac
import time

TOLERANCE_SECONDS = 300


def verify_upvotepulse_webhook(
    secret: str,
    raw_body: bytes,
    timestamp_header: str,
    signature_header: str,
) -> bool:
    try:
        ts = int(timestamp_header)
    except (TypeError, ValueError):
        return False

    if abs(int(time.time()) - ts) > TOLERANCE_SECONDS:
        return False

    parts = dict(
        item.split("=", 1) for item in signature_header.split(",") if "=" in item
    )
    if parts.get("t") != str(ts) or "v1" not in parts:
        return False

    signed_payload = f"{ts}.".encode("utf-8") + raw_body
    expected = hmac.new(
        secret.encode("utf-8"), signed_payload, hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(parts["v1"].lower(), expected)
```

UpvotePulse is an independent read-only data service unaffiliated with Reddit, Inc.
