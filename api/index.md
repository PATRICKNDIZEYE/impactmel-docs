# API reference

<p class="lead">The ImpactMEL REST API (<code>v1</code>) gives BI tools, data warehouses, and reporting scripts read-only access to your workspace's projects, indicators, reporting periods, and approved indicator results.</p>

## Base URL

Call the API against your workspace's own address, prefixed with `/api/v1`:

```text
https://<your-workspace>.impactmel.com/api/v1
```

On a Custom domain or an Organisation-Hosted server, replace `<your-workspace>.impactmel.com` with your deployment's domain:

```text
https://<your-domain>/api/v1
```

::: tip Path prefix note
Your workspace proxies `/api/*` to the ImpactMEL API backend. When you call `GET /api/v1`, the `endpoints` array in the JSON payload lists the backend paths (`/v1/projects`, `/v1/indicators`, `/v1/periods`, `/v1/results`). Always call them through your workspace origin with the `/api` prefix (for example, `https://meridian.impactmel.com/api/v1/results`).
:::

## Plan availability

The `/api/v1` REST API is included on all active standard workspaces across every plan:

- **Standard** (Managed Cloud)
- **Custom** (Managed Dedicated)
- **Organisation-Hosted** (Self-Hosted)

It is **not** available on funder-only workspaces or suspended workspaces.

## Read-only scope and data ingestion

The `/api/v1` API is currently **read-only**. It is designed for reporting, BI dashboards (Power BI, Looker Studio, Metabase), and data-warehouse pulls, and it returns **approved figures only** — drafts, submitted figures waiting for review, and returned figures are never exposed.

To bring data **into** ImpactMEL today, use one of the built-in ingestion routes (all of which put incoming figures through your review and approval workflow):

- **Field forms** (including offline capture via Service Worker and IndexedDB and public collection links) — see [Collecting data](/manual/collecting-data).
- **Excel and CSV import** (with downloadable templates and run history) — see [Excel and CSV](/manual/integrations#excel-and-csv).
- **KoboToolbox connector** (manual or scheduled sync) — see [KoboToolbox](/manual/integrations#kobotoolbox).
- **DHIS2 connector** (manual or scheduled import, plus approved-figure export) — see [DHIS2](/manual/integrations#dhis2).

## Quick start

1. Create an API key in **Settings → Integrations → API keys** (see [Authentication and keys](/api/authentication)).
2. Verify your key against the root endpoint:

```bash
curl -H "Authorization: Bearer imk_YOUR_KEY" \
  "https://your-workspace.impactmel.com/api/v1"
```

3. Pull approved results:

```bash
curl -H "Authorization: Bearer imk_YOUR_KEY" \
  "https://your-workspace.impactmel.com/api/v1/results?limit=100&page=1"
```

## Pagination

Every list endpoint (`/api/v1/projects`, `/api/v1/indicators`, `/api/v1/periods`, and `/api/v1/results`) returns a paginated JSON envelope:

```json
{
  "data": [],
  "page": 1,
  "limit": 50,
  "total": 124,
  "has_more": true
}
```

| Parameter | Type | Default | Limits | Description |
|---|---|---|---|---|
| `page` | integer | `1` | Whole number `>= 1` | 1-based page number. |
| `limit` | integer | `50` | Whole number `>= 1`, capped at `200` | Rows per page. Values above `200` are silently capped at `200`. |

Continue incrementing `page` while `has_more` is `true`.

## Rate limiting

Each API key is limited to **60 requests per 60-second fixed window**.

Every authenticated response includes rate-limit and cache headers:

| Header | Meaning |
|---|---|
| `X-RateLimit-Limit` | Maximum requests allowed per window (`60`). |
| `X-RateLimit-Remaining` | Requests remaining in the current 60-second window. |
| `X-RateLimit-Reset` | Seconds until the current window resets. |
| `Cache-Control` | Always `no-store`. |
| `Retry-After` | Present on `429` responses; seconds to wait before retrying. |

When a key exceeds 60 requests in a 60-second window, the API returns `429 Too Many Requests`. Space out paginated pulls or pause for `Retry-After` seconds before retrying.

## Error codes

Errors return JSON with `statusCode`, `message`, and (for standard HTTP errors) `error`:

| Status | When it happens | Example response |
|---|---|---|
| `400 Bad Request` | Invalid `page`, `limit`, UUID filter (`project_id`, `indicator_id`, `period_id`), or `updated_since` date. | `{"statusCode":400,"message":"project_id must be an id.","error":"Bad Request"}` |
| `401 Unauthorized` | Missing key header, unknown or revoked key, or key belongs to a non-active or funder-only workspace. | `{"statusCode":401,"message":"This API key is not valid or has been revoked.","error":"Unauthorized"}` |
| `429 Too Many Requests` | The API key exceeded 60 requests within its current 60-second window. | `{"statusCode":429,"message":"Too many requests. This key may make 60 requests a minute; try again in 14 seconds."}` |

## Next steps

- [Authentication and keys](/api/authentication) — creating, sending, rotating, and revoking keys.
- [Endpoints reference](/api/endpoints) — query parameters, response schemas, and examples for all five `/api/v1` endpoints.
