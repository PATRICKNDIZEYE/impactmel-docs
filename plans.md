# Plans

<p class="lead">ImpactMEL is priced by how it is hosted and isolated, and whether you want it customised. The <a href="https://www.impactmel.com/pricing">pricing page</a> is the source of truth for plans and prices; this page explains what each plan runs on and how plans work in the product.</p>

## Managed cloud plans

| Plan | Hosting & isolation | Customisation |
|---|---|---|
| **Standard** ($219/month or $2,628/year) | Shared managed cloud on Contabo GmbH (Germany, EU) with strict application-level tenant scoping (`<slug>.impactmel.com`, host-only cookies, per-request organisation checks, logically separated PostgreSQL database and private storage volume) | None — the full platform as it is |
| **Custom** ($549/month or $6,588/year) | Dedicated, isolated instance managed by ImpactMEL: own application containers, separate PostgreSQL database, separate private file storage volume, separate encryption/signing secrets, and separate backups (hosted in EU/Germany, or on a client-specified dedicated host where contracted) | Your framework, forms, reports and workflows configured and set up with our team |

Every active Standard, Custom, and Organisation-Hosted workspace includes the full platform: results frameworks, offline-capable field forms, approvals, evidence, dashboards, PDF/Word/Excel reports, DHIS2 and KoboToolbox connectors, Excel/CSV imports, Google/Microsoft SSO and TOTP 2FA, and the [read-only REST API](/api/). There is no charge per project, indicator, record, participant, or file.

Cloud plans can be paid monthly or yearly, by card or by invoice.

## Organisation-Hosted (on your own servers)

Organisation-Hosted deployments run ImpactMEL entirely on your organisation's own Linux server and infrastructure via Docker Compose (on-premise or on your own AWS, Azure, or GCP servers). ImpactMEL never hosts or touches the data. See the [pricing page](https://www.impactmel.com/pricing) or write to [inquiries@impactmel.com](mailto:inquiries@impactmel.com).

## In the product

- Choose your plan when you [sign up](/getting-started/sign-up).
- Change plan or payment method in [Plans and billing](/manual/administration#plans-and-billing).
- Funder-only workspaces do not have access to the `/api/v1` REST API.
