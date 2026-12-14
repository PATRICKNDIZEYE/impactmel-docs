# Security and data

<p class="lead">This page summarises the security controls, hosting isolation and data handling in ImpactMEL today. For subprocessor details and questions from your IT reviewer, see the <a href="https://www.impactmel.com/trust/security-overview">security overview</a>, <a href="https://www.impactmel.com/trust/hosting-and-residency">hosting and residency</a>, and <a href="https://www.impactmel.com/legal/subprocessors">subprocessors</a> pages.</p>

## Certification

ImpactMEL is not yet certified against SOC 2 or ISO 27001. Every control listed below is in place in the shipped system today and can be demonstrated in a session with your IT reviewer present.

## Tenant and infrastructure isolation

How your workspace is isolated depends on your plan:

- **Standard (Managed Cloud).** Runs on ImpactMEL's shared managed cloud environment hosted on **Contabo GmbH (Germany, EU)** with strict application-level tenant scoping. Every workspace has its own `<slug>.impactmel.com` address, host-only session cookies, and per-request organisation ownership checks, sharing the underlying PostgreSQL database and private file storage volume with logical tenant separation.
- **Custom (Managed Dedicated).** Runs in a **dedicated, isolated instance** managed by ImpactMEL — its own application containers, separate PostgreSQL database, separate private file storage volume, separate encryption and signing secrets, and separate backups. Hosted on Contabo GmbH in Germany (EU), or on a client-specified dedicated host where contracted.
- **Organisation-Hosted (Self-Hosted).** Runs entirely on your organisation's own Linux server and infrastructure via Docker Compose (on-premise or in your own AWS, Azure, or GCP environment). ImpactMEL never hosts or touches the data.

## Encryption and file storage

- **In transit.** Every page, API call, and connector request uses **TLS 1.2 / 1.3** (Let's Encrypt certificates with HSTS).
- **Secrets and credentials.** Stored integration credentials (DHIS2 passwords and KoboToolbox tokens) and TOTP 2FA secrets are protected with application-level **AES-256-GCM** encryption. Passwords and verification codes are hashed with **bcrypt**; API keys and one-time 2FA recovery codes are hashed with **SHA-256**. Note: ImpactMEL does not claim full-disk or PostgreSQL TDE encryption at rest on managed cells where it is not enabled.
- **Private client files vs public branding.** Private client files — evidence attachments, uploaded documents, field photos, and budget imports — are stored on the workspace's private local storage volume behind authenticated role-based access checks. They are **never** stored on Cloudinary. Cloudinary is used strictly for public branding assets (organisation logos, instance marks, and user profile avatars).

## Sign-in and authentication

- **Email and password** with email address verification and rate limiting on sign-in attempts per IP address and per account.
- **Google and Microsoft sign-in.** Optional sign-in with **Google** or **Microsoft** (Entra ID / work account). SAML and generic OIDC are not implemented.
- **Require SSO.** Organisation admins can turn on **Require SSO** to disable password sign-in so every member signs in with Google or Microsoft.
- **Two-factor authentication (2FA).** TOTP authenticator app plus one-time backup recovery codes for password-based logins. Users can enable 2FA individually, or an organisation admin can require 2FA across the organisation.
- **Invitations, not shared accounts.** External collaborators join through organisation invitations so every action has a named person behind it.

## Access control, audit trail and sharing

- **Role-based access.** Seven built-in roles built from editable permission sets, plus custom roles. Viewers, field officers, and programme managers are narrowed to the projects they are assigned. See [Roles](/roles/).
- **Audit trail and access logs.** Each audit event records who acted, on what, the action, and the full state before and after the change. Access logs record views, shared link opens, and API requests.
- **Expiring, revocable share links.** Read-only links for published reports (`/r/<token>`) and dashboards (`/s/<token>`) carry a configurable expiry (**30 days**, **90 days** default, **1 year**, or **no expiry**). Expiry dates can be changed or extended at any time, links can be revoked immediately (`410 Gone` when expired, `404` when revoked), and every open is logged in the workspace's access log. See [Sharing dashboards](/manual/sharing-dashboards) and [Reports](/manual/reports#share-a-report).
- **Published report snapshots.** Every published report records a SHA-256 payload hash, so a figure quoted to a donor can be reproduced exactly as it stood on the day it was published.
- **Read-only API.** Programmatic access uses SHA-256 hashed API keys scoped strictly to the workspace, returning approved figures only, rate-limited per key and recorded in the access and activity logs. See [API Reference](/api/).

## Backups and operations

- **Automated backups** with an off-site copy kept outside the primary hosting provider.
- **Key-only server access.** Infrastructure access uses SSH keys only, never passwords.

## Your data and GDPR

- **Ownership and export.** Your organisation owns its data in managed cloud and self-hosted deployments alike, and can export reports (Word, PDF, Excel), CSV lists, and approved figures via the API at any time. Export is a separate role permission from viewing for signed-in users.
- **Participant data erasure.** To handle right-to-erasure requests without breaking programme totals, organisation admins can permanently **Erase / Anonymise** a participant who has attendance records. Personal identifiers (name, phone, email, national ID, date of birth, address/location, household member details, and attendance notes) are irreversibly stripped while aggregate attendance records and indicator counts remain intact for audit integrity, and the erasure is recorded in the audit trail without retaining erased PII. See [Participants and registers](/manual/participants#a-participants-record).
- **GDPR contact.** ImpactMEL is GDPR compliant. Write to [inquiries@impactmel.com](mailto:inquiries@impactmel.com) for data protection questions or requests.

## AI and your data

AI features work from your workspace's own data, are powered by Anthropic's Claude only when enabled, and are optional. An organisation administrator can switch AI off for the workspace at any time. See [AI features](/manual/ai).
