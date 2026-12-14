# Endpoints

<p class="lead">Complete reference for all five read-only endpoints under <code>https://&lt;your-workspace&gt;.impactmel.com/api/v1</code>. Every endpoint requires an API key and returns JSON.</p>

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1` | Verify the key and see which organisation it belongs to. |
| `GET` | `/api/v1/projects` | List projects with their parent programme. |
| `GET` | `/api/v1/indicators` | List indicator definitions, optionally filtered by project. |
| `GET` | `/api/v1/periods` | List reporting periods ordered by start and end date. |
| `GET` | `/api/v1/results` | List approved indicator results with disaggregation breakdowns. |

---

## `GET /api/v1`

Returns the API version, the organisation bound to the presented API key, and the list of resource paths. Use this endpoint as a lightweight health and credential check.

### Request

```bash
curl -H "Authorization: Bearer imk_YOUR_KEY" \
  "https://your-workspace.impactmel.com/api/v1"
```

### Response

```json
{
  "version": "v1",
  "organisation": {
    "id": "8e1c4a20-5c1a-4d8e-9b2f-10a23b45c678",
    "name": "Meridian Impact Alliance"
  },
  "endpoints": [
    "/v1/projects",
    "/v1/indicators",
    "/v1/periods",
    "/v1/results"
  ]
}
```

| Field | Type | Description |
|---|---|---|
| `version` | string | Always `"v1"`. |
| `organisation` | object \| null | `{ id, name }` of the workspace bound to the API key. |
| `endpoints` | string[] | Backend resource paths; prefix with `/api` on your workspace domain. |

---

## `GET /api/v1/projects`

Lists projects in your organisation, ordered by `name`, then `id`.

### Query parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `page` | integer | `1` | 1-based page number (`>= 1`). |
| `limit` | integer | `50` | Rows per page (`1`–`200`). |

### Request

```bash
curl -H "Authorization: Bearer imk_YOUR_KEY" \
  "https://your-workspace.impactmel.com/api/v1/projects?limit=50&page=1"
```

### Response

```json
{
  "data": [
    {
      "id": "0b6a1a52-6f0e-4d0b-9a55-3a2f8e0c1d11",
      "code": "WASH-01",
      "name": "Northern District Clean Water Access",
      "description": "Community borehole rehabilitation and hygiene training.",
      "status": "active",
      "start_date": "2026-01-01",
      "end_date": "2027-12-31",
      "currency": "USD",
      "programme_id": "4d2e9b11-1182-4a9c-b410-9c8e7d6a5b4c",
      "programme_name": "Rural Water & Sanitation",
      "updated_at": "2026-09-18T11:24:09.412Z"
    }
  ],
  "page": 1,
  "limit": 50,
  "total": 1,
  "has_more": false
}
```

| Field | Type | Description |
|---|---|---|
| `id` | string (UUID) | Project ID. |
| `code` | string \| null | Project code. |
| `name` | string | Project name. |
| `description` | string \| null | Project description. |
| `status` | string | Project status (e.g. `planning`, `active`, `on_hold`, `completed`, `cancelled`). |
| `start_date` | string \| null | Start date (`YYYY-MM-DD`). |
| `end_date` | string \| null | End date (`YYYY-MM-DD`). |
| `currency` | string \| null | Project currency code (e.g. `USD`). |
| `programme_id` | string (UUID) | Parent programme ID. |
| `programme_name` | string | Parent programme name. |
| `updated_at` | string (ISO 8601) | Last modification timestamp. |

---

## `GET /api/v1/indicators`

Lists indicator definitions in your organisation, ordered by `code` (nulls last), `name`, then `id`.

### Query parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `project_id` | string (UUID) | — | Optional. Return only indicators belonging to this project. |
| `page` | integer | `1` | 1-based page number (`>= 1`). |
| `limit` | integer | `50` | Rows per page (`1`–`200`). |

### Request

```bash
curl -H "Authorization: Bearer imk_YOUR_KEY" \
  "https://your-workspace.impactmel.com/api/v1/indicators?project_id=0b6a1a52-6f0e-4d0b-9a55-3a2f8e0c1d11&limit=50&page=1"
```

### Response

```json
{
  "data": [
    {
      "id": "9f3c7e21-8b4d-4c1a-a205-7e6f5d4c3b2a",
      "project_id": "0b6a1a52-6f0e-4d0b-9a55-3a2f8e0c1d11",
      "code": "IND-1.1",
      "name": "People with access to safe drinking water",
      "definition": "Unique residents within 500m of a functional rehabilitated water point.",
      "level": "output",
      "data_type": "number",
      "unit": "People",
      "direction": "increase_good",
      "aggregation": "sum",
      "frequency": "quarterly",
      "baseline_value": 1200,
      "baseline_date": "2026-01-15",
      "is_active": true,
      "updated_at": "2026-08-04T09:12:40.000Z"
    }
  ],
  "page": 1,
  "limit": 50,
  "total": 1,
  "has_more": false
}
```

| Field | Type | Description |
|---|---|---|
| `id` | string (UUID) | Indicator ID. |
| `project_id` | string (UUID) | Project ID the indicator belongs to. |
| `code` | string \| null | Indicator code. |
| `name` | string | Indicator name. |
| `definition` | string \| null | Indicator definition. |
| `level` | string \| null | Framework level (e.g. `impact`, `outcome`, `output`). |
| `data_type` | string | Value type (e.g. `number`, `percentage`, `currency`, `text`, `boolean`). |
| `unit` | string \| null | Unit name (e.g. `People`, `%`). |
| `direction` | string \| null | Progress direction (e.g. `increase_good`, `decrease_good`, `target_range`). |
| `aggregation` | string \| null | Aggregation method (`sum`, `average`, `latest`, `min`, `max`). |
| `frequency` | string \| null | Reporting frequency (`monthly`, `quarterly`, `termly`, `annual`, `custom`). |
| `baseline_value` | number \| null | Baseline numeric value. |
| `baseline_date` | string \| null | Baseline date (`YYYY-MM-DD`). |
| `is_active` | boolean | Whether the indicator is active. |
| `updated_at` | string (ISO 8601) | Last modification timestamp. |

---

## `GET /api/v1/periods`

Lists reporting periods in your organisation, ordered by `start_date`, `end_date`, then `id`.

### Query parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `page` | integer | `1` | 1-based page number (`>= 1`). |
| `limit` | integer | `50` | Rows per page (`1`–`200`). |

### Request

```bash
curl -H "Authorization: Bearer imk_YOUR_KEY" \
  "https://your-workspace.impactmel.com/api/v1/periods?limit=50&page=1"
```

### Response

```json
{
  "data": [
    {
      "id": "3a7b2c19-9d0e-4f1a-8b3c-2d4e6f8a0b1c",
      "name": "Q3 2026",
      "type": "quarter",
      "start_date": "2026-07-01",
      "end_date": "2026-09-30",
      "due_date": "2026-10-10",
      "status": "closed",
      "fiscal_year": 2026
    }
  ],
  "page": 1,
  "limit": 50,
  "total": 1,
  "has_more": false
}
```

| Field | Type | Description |
|---|---|---|
| `id` | string (UUID) | Reporting period ID. |
| `name` | string | Period label (e.g. `Q3 2026`). |
| `type` | string | Period type (`month`, `quarter`, `semiannual`, `year`, `custom`). |
| `start_date` | string | Period start date (`YYYY-MM-DD`). |
| `end_date` | string | Period end date (`YYYY-MM-DD`). |
| `due_date` | string \| null | Submission due date (`YYYY-MM-DD`). |
| `status` | string | Period status (`open`, `closed`, `locked`). |
| `fiscal_year` | number \| null | Fiscal year number. |

---

## `GET /api/v1/results`

Lists **approved indicator figures only**, with any disaggregation breakdowns attached. Drafts, submitted figures waiting for review, returned figures, and null actual values are never returned (matching the same approval rule used by ImpactMEL dashboards and reports).

Rows are ordered by `period_start`, `period_end`, `indicator_code` (nulls last), `indicator_name`, then `id`.

### Query parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `project_id` | string (UUID) | — | Optional. Filter results to one project. |
| `indicator_id` | string (UUID) | — | Optional. Filter results to one indicator. |
| `period_id` | string (UUID) | — | Optional. Filter results to one reporting period. |
| `updated_since` | string (ISO date or datetime) | — | Optional. Return results with `updated_at >= updated_since`. Must start with `YYYY-MM-DD` (for example `2026-07-01` or `2026-07-01T00:00:00Z`). |
| `page` | integer | `1` | 1-based page number (`>= 1`). |
| `limit` | integer | `50` | Rows per page (`1`–`200`). |

### Request

```bash
curl -H "Authorization: Bearer imk_YOUR_KEY" \
  "https://your-workspace.impactmel.com/api/v1/results?updated_since=2026-07-01&limit=100&page=1"
```

### Response

```json
{
  "data": [
    {
      "id": "c4e8a1b2-3d5f-4a7c-9e1b-6d2f4a8c0e12",
      "project_id": "0b6a1a52-6f0e-4d0b-9a55-3a2f8e0c1d11",
      "indicator_id": "9f3c7e21-8b4d-4c1a-a205-7e6f5d4c3b2a",
      "indicator_code": "IND-1.1",
      "indicator_name": "People with access to safe drinking water",
      "unit": "People",
      "period_id": "3a7b2c19-9d0e-4f1a-8b3c-2d4e6f8a0b1c",
      "period_name": "Q3 2026",
      "period_start": "2026-07-01",
      "period_end": "2026-09-30",
      "value": 3450,
      "status": "approved",
      "approved_at": "2026-10-08T14:35:22.180Z",
      "updated_at": "2026-10-08T14:35:22.180Z",
      "breakdown": [
        {
          "dimension": "Gender",
          "label": "Female",
          "value": 1820
        },
        {
          "dimension": "Gender",
          "label": "Male",
          "value": 1630
        }
      ]
    }
  ],
  "page": 1,
  "limit": 100,
  "total": 1,
  "has_more": false
}
```

| Field | Type | Description |
|---|---|---|
| `id` | string (UUID) | Indicator report ID. |
| `project_id` | string (UUID) | Project ID. |
| `indicator_id` | string (UUID) | Indicator ID. |
| `indicator_code` | string \| null | Indicator code. |
| `indicator_name` | string | Indicator name. |
| `unit` | string \| null | Unit name. |
| `period_id` | string (UUID) | Reporting period ID. |
| `period_name` | string | Reporting period name. |
| `period_start` | string | Period start date (`YYYY-MM-DD`). |
| `period_end` | string | Period end date (`YYYY-MM-DD`). |
| `value` | number | Approved numeric actual value. |
| `status` | string | Always `"approved"`. |
| `approved_at` | string (ISO 8601) \| null | Timestamp when the figure was approved. |
| `updated_at` | string (ISO 8601) | Last modification timestamp of the record. |
| `breakdown` | array | Disaggregated breakdown rows (`{ dimension, label, value }`), ordered by dimension name and option sort order. Empty array `[]` when no breakdowns are recorded. |

::: tip Incremental syncs
To sync only recently approved or updated figures into a data warehouse, record the maximum `updated_at` timestamp from your last successful run and pass it as `updated_since` on the next run. Because `updated_since` is inclusive (`>=`), upsert rows by `id` on your side to avoid duplicates.
:::
