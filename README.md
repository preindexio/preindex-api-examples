# PreIndex API examples

Working examples for the [PreIndex](https://preindex.io) REST API in **cURL**, **Python** and **Node.js**: submit URLs for Google indexing, check a project's progress and download the report.

Full reference: [preindex.io/documentation](https://preindex.io/documentation)

## Before you start

1. Create a free account at [preindex.io](https://preindex.io) and open the **API** page in the dashboard to create a key. Keys start with `pi_live_`.
2. Put the key in an environment variable, never in code you commit:

   ```bash
   export PREINDEX_API_KEY="pi_live_..."
   ```

Every request sends the key in the `X-API-Key` header. The base URL is `https://preindex.io/api/v1`.

## Endpoints

| Method | Path | What it does | Cost |
|---|---|---|---|
| POST | `/indexing/standard` | Submit up to 499 URLs, indexed over 12–24 hours, optional `dripfeed` of 1–30 days | 1 credit / URL, refunded if not indexed |
| POST | `/indexing/instant` | Submit up to 499 URLs at top priority, most crawled in ~2 minutes (paid plans) | 2 credits / URL |
| POST | `/projects` | Either speed in one endpoint: set `"service": "standard"` or `"instant"` | 1–2 credits / URL |
| GET | `/projects?page=1&limit=20` | List your projects | Free |
| GET | `/projects/{project_id}` | Indexed, pending and failed counts for one project | Free |
| GET | `/projects/{project_id}/report?format=csv` | Every URL with its status, as JSON or CSV | Free |
| GET | `/credits/balance` | Credits left and your plan | Free |

On `POST /projects`, a missing `service` is treated as **instant**, so always set it.

## Run the examples

```bash
# cURL
bash curl/examples.sh

# Python 3.8+ (standard library only)
python3 python/submit_urls.py https://example.com/page-1 https://example.com/page-2

# Node.js 18+ (built-in fetch, no packages)
node node/submit-urls.mjs https://example.com/page-1 https://example.com/page-2
```

The Python and Node scripts submit the URLs to **Standard** indexing, print the `project_id`, then check the project's progress.

## Good to know

- **Retries are safe with an `Idempotency-Key`.** Send a new UUID with each submission. If a request times out, send it again with the same key: you get the first result back and are not charged twice. Reusing a key for a different request returns `409`.
- **Rate limit:** 120 requests per minute per key. Above that the API returns `429`.
- **Errors** come back as JSON with `success: false`, an `error` code and a `message`. The common ones:

  | Status | `error` | Meaning |
  |---|---|---|
  | 401 | `invalid_api_key`, `revoked_api_key` | Key missing, wrong or revoked |
  | 402 | `insufficient_credits` | Not enough credits; the body includes `credits_required` and `credits_available` |
  | 403 | `paid_plan_required` | Instant indexing on a free plan |
  | 409 | `idempotency_key_reused` | Same key, different request |
  | 429 | `rate_limit_exceeded` | Slow down |
  | 503 | | Briefly unavailable; nothing was charged. Wait for `Retry-After` and retry |

## Help

Questions or a bug in these examples? Open an issue here, or contact [PreIndex support](https://preindex.io/support).

## License

MIT
