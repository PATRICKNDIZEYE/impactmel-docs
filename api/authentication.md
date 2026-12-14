# Authentication and keys

<p class="lead">Every request to <code>/api/v1</code> authenticates with a workspace API key prefixed with <code>imk_</code>. Each key is bound to one organisation and grants read-only access to approved workspace data.</p>

## Who can manage API keys

Creating, listing, and revoking API keys requires both `integrations:write` and `organizations:write` permissions. By default, **Owners** and **Organisation admins** hold both.

## Creating an API key

1. Open **Settings → Integrations** in your workspace.
2. Under **API**, choose **API keys and reference**.
3. Enter a descriptive name (1 to 80 characters) naming the system that will use it, for example `Power BI board report` or `Warehouse nightly sync`.
4. Choose **Create key**.
5. **Copy the full key immediately.** The plaintext key (for example `imk_aBcDeFgHiJkLmNoPqRsTuVwXyZ0123456789-_ab`) is shown **once** and never again. ImpactMEL stores only its SHA-256 hash and a 10-character display prefix (`imk_...`).

### Limits and defaults

- **Maximum active keys:** up to **10 active keys** per workspace. Revoke an unused key before creating another if you reach the limit.
- **Key format:** `imk_` prefix followed by 30 cryptographically random bytes encoded as base64url.
- **Scopes:** there are currently no per-key scopes — every active key has read-only access to all five `/api/v1` endpoints for its workspace.
- **Expiry:** API keys do not expire automatically. Rotate them on a regular schedule using the zero-downtime procedure below.

### Workspace management endpoints

The Settings UI manages keys through authenticated workspace session endpoints (JWT cookie/Bearer, not API key):

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/integrations/api-keys` | List active and revoked keys for the organisation (returns metadata and `prefix`, never plaintext). |
| `POST` | `/api/integrations/api-keys` | Create a key (`{"name": "..."}`; rate-limited to 20 creations/minute). Returns the plaintext `key` once. |
| `DELETE` | `/api/integrations/api-keys/:id` | Soft-revoke a key immediately. |

## Sending your API key

You can send the key in either header:

### `Authorization: Bearer` (recommended)

```bash
curl -H "Authorization: Bearer imk_YOUR_KEY" \
  "https://your-workspace.impactmel.com/api/v1/projects"
```

### `x-api-key`

```bash
curl -H "x-api-key: imk_YOUR_KEY" \
  "https://your-workspace.impactmel.com/api/v1/projects"
```

If both headers are sent, `Authorization: Bearer` is checked first. Requests missing a valid key receive `401 Unauthorized`:

```json
{
  "statusCode": 401,
  "message": "Send your API key in the Authorization header: \"Authorization: Bearer <key>\"."
}
```

## Organisation scoping and workspace isolation

You never pass an `organisation_id` parameter in the request. ImpactMEL resolves the organisation exclusively from the SHA-256 hash of the presented API key, and every SQL query is bound to that organisation.

Only keys belonging to an **active**, **standard** workspace authenticate. Keys for suspended workspaces or funder-only workspaces are rejected with `401 Unauthorized`.

## Zero-downtime key rotation

Because a workspace can hold up to 10 active keys simultaneously, you can rotate keys with zero downtime:

1. **Create a replacement key** in **Settings → Integrations → API keys** with a dated name (for example `Power BI 2026-Q4`).
2. **Update your consumer** (Power BI credential store, ETL secret manager, or environment variable) to use the new key.
3. **Verify** the consumer receives `200 OK` from `GET /api/v1` and that the new key's **Last used** timestamp updates in Settings.
4. **Revoke the old key** in **Settings → Integrations → API keys**.

## Revoking a key

Choose **Revoke** beside any key in **Settings → Integrations → API keys** and confirm. Revocation is immediate: the key is soft-revoked (`revokedAt` is stamped), kept in the list for audit history, and every subsequent request using it fails at once with `401 Unauthorized`:

```json
{
  "statusCode": 401,
  "message": "This API key is not valid or has been revoked."
}
```

## Logging and audit trail

- **Access log:** every authenticated `/api/v1` request writes an entry to the workspace's access log recording the endpoint path (`api:/v1/...`), key ID, client IP address, and `User-Agent`.
- **Activity log (audit trail):** creating a key, revoking a key, and the **first API call of each day** for a key are recorded in the workspace's Activity log (`entityType: "api_key"`).
- **Last used:** each key's `lastUsedAt` timestamp updates at most once per minute while in active use.

## Security best practices

- **One key per system.** Create separate keys for Power BI, your data warehouse, and ad-hoc scripts so you can revoke one integration without interrupting the others.
- **Never commit keys or expose them in browser code.** Store keys in your BI tool's encrypted credential store or a server-side secret manager / environment variable.
- **Rotate on personnel changes.** If someone with access to a stored key leaves the team or a key may have leaked, rotate and revoke it immediately.
