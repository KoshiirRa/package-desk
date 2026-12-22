# Package Desk design

> Agreed with the owner on 2026-12-22. Changes to the decisions in §2 need the owner's approval on an issue.

## 1. Goal and non-goals

**Goal.** One place for a household to track every package it's waiting for. Members add packages themselves, any number of AI agents add them on someone's behalf, or Package Desk finds them in shipping emails. It checks carriers on a schedule and tells people and agents about the changes that matter.

**Scale.** One household per instance, several members, a few dozen active packages, one to many agents.

**Non-goals**
- No shipping labels, rate shopping or returns.
- No multi-tenant hosting: one instance is one household.
- No storage of delivery addresses, payment data or full email bodies.
- No real-time precision: updates within the polling cadence are enough.

## 2. Decisions

| # | Topic | Decision |
| :--- | :--- | :--- |
| D1 | Form | Standalone service, one Docker image, works with 1…N agents |
| D2 | Audience | Multi-user household: members with their own logins |
| D3 | Visibility | Everyone sees all packages. Only the owner (or an admin) edits or archives. **Private** packages are visible only to their owner, not even to admins, who see a count. A built-in **`house`** owner holds shared packages any member can edit. |
| D4 | Agent identity | **Personal agents** connect via OAuth and act as one user with scopes that user approves. **Service clients** (automations, the Linear adapter, email intake) are created by an admin with static tokens and can add for any member. Every write records which client made it. |
| D5 | Human login | Local accounts with passkeys, password + TOTP fallback. OIDC may come later. |
| D6 | Interfaces | REST + MCP core, a full but plain server-rendered web UI, and optional intake adapters |
| D7 | Exposure | Designed for public HTTPS behind a reverse proxy, with a built-in OAuth 2.1 server for MCP connectors |
| D8 | Change feed | Pull (`/changes` cursor, MCP `list_changes`), signed outbound webhooks, per-user Apprise notifications, Linear status comments |
| D9 | Tracking data | Direct USPS, UPS and FedEx adapters, plus one pluggable aggregator chosen by a live test. Free tiers first; paid aggregators stay possible through the same interface. |
| D10 | Email intake | Per-user IMAP polling, plus a forwarding address (a shared intake mailbox over IMAP *or* a signed raw-email webhook) |
| D11 | Email parsing | Rules first, optional LLM fallback (any OpenAI-compatible endpoint, off by default) |
| D12 | Email → package | Auto-add when confident, otherwise a **Suggested** queue approved by the user, or by an agent via MCP |
| D13 | Linear | Linear adapter in 0.1 |
| D14 | Stack | TypeScript / Node, SQLite (see [`AGENTS.md`](../AGENTS.md)) |
| D15 | License | AGPL-3.0, image on GHCR |
| D16 | Releases | 0.1 core + Linear, 0.2 OAuth/MCP/webhooks, 0.3 email |
| D17 | Defaults | New users are notified on out for delivery, delivered and exceptions (including expired), plus a daily 07:00 "arriving today" digest in the instance time zone. Packages auto-archive 14 days after delivery or expiry. **Nothing is pruned by default.** |
| D18 | IMAP auth | App passwords first, provider OAuth later |

## 3. Architecture

```mermaid
flowchart LR
    People(["Members · web UI"]) --> UI
    PA["Personal agents (OAuth)"] --> MCP & REST
    SC["Service clients (token)"] --> REST
    subgraph PD["package-desk container"]
        UI["Web UI"]
        REST["REST /v1"]
        MCP["MCP /mcp"]
        AUTH["Accounts · passkeys · OAuth 2.1"]
        CORE[("Core + SQLite")]
        SCHED["Scheduler"]
        INTAKE["Intake: Linear · IMAP · email webhook"]
        NOTIFY["Notifier"]
    end
    UI & REST & MCP --> AUTH --> CORE
    INTAKE --> CORE
    SCHED --> Providers["USPS · UPS · FedEx · aggregator"]
    SCHED --> CORE --> NOTIFY
    NOTIFY --> Apprise["apprise-api sidecar (optional)"]
    NOTIFY --> Hooks(["Webhook subscribers"])
```

There is one Node process: the HTTP server plus an in-process scheduler with a persisted `next_check_at` (no Redis). The only optional sidecar is `caronc/apprise-api`. Without it, built-in ntfy, Discord-webhook and generic-webhook channels still work.

## 4. Identity and permissions

- **Users**: role `admin` or `member`, plus a unique **handle** that intake adapters use (`for: <handle>`). The first user to sign up becomes admin, and after that admins invite. `house` is a built-in pseudo-user: it can't log in and can't own private packages.
- **Login**: passkeys (WebAuthn), with password (argon2id) + TOTP fallback and recovery codes. Secure cookie sessions, CSRF protection, rate limits and lockout.
- **Personal agents (OAuth 2.1)**:
  - Authorization code + PKCE, dynamic client registration, and protected-resource / authorization-server metadata, following the **current MCP authorization spec revision** (check it when implementing).
  - A consent page shows the scopes: `packages:read`, `packages:write`, `packages:read_private_own`.
  - Short-lived access tokens and rotating refresh tokens. The user's **Connected agents** page lists clients with **Revoke**.
- **Service clients**: created by an admin, with the token shown once and stored as a hash. Scopes: `packages:write_any`, `intake:email`, `linear:adapter`.

| Actor | Sees | Edits / archives |
| :--- | :--- | :--- |
| Member (or their personal agent) | Non-private packages, plus their own private ones | Their own and `house` packages |
| Admin | Same as a member (others' private packages show only as a count) | Any non-private package, plus users and clients |
| Service client | Non-private packages, plus private ones it created | Packages it created |

## 5. Interfaces

### 5.1 REST `/v1`

| Method | Path | Purpose |
| :--- | :--- | :--- |
| `POST` | `/packages` | Add a package: `{tracking_number, carrier?, label, owner?, private?, source, source_ref?}`. Returns `201` when new, `200 {"created": false}` when it already exists. |
| `GET` | `/packages?status=&owner=&arriving=today` | List packages |
| `GET` / `PATCH` / `DELETE` | `/packages/{id}` | Read with events / edit / archive |
| `GET` | `/changes?since=<cursor>` | Status changes visible to the caller |
| `GET` / `POST` | `/suggestions`, `/suggestions/{id}/approve` | Suggested queue |
| `POST` | `/intake/email` | Signed raw-email webhook |
| `CRUD` | `/webhooks` | Outbound webhook subscriptions |
| `GET` | `/healthz`, `/metrics` | Health check, Prometheus |

An OpenAPI document is generated from the route schemas.

### 5.2 MCP `/mcp` (Streamable HTTP)

Tools:
- `add_package`
- `list_packages`
- `get_package`
- `list_changes`
- `update_package`
- `archive_package`
- `list_suggestions`
- `approve_suggestion`

Output is structured data, and carrier event text is labeled as untrusted.

### 5.3 Web UI

- **Home**: arriving today, in transit, needs attention, recently delivered.
- **Package pages**: add, edit and archive, with an event timeline.
- **Suggested queue**.
- **Settings**: notifications, mail sources, connected agents.
- **Admin**: users, service clients, provider status, Linear adapter, health.

Mobile-friendly and accessible.

### 5.4 Idempotency

- **Natural key**: `(carrier, normalized tracking number)` among non-archived packages. Normalized means uppercase with spaces and dashes removed.
- **Re-adding**: returns the existing package. A different user re-adding it becomes a watcher.
- **API retries**: an optional `Idempotency-Key` header makes them safe.
- **Repeat-safe internals**: events are deduplicated by a hash of `(time, status, description)`, and deliveries by `(target, event)`.

## 6. Tracking and notifications

**Routing**
1. Detect the carrier by pattern and check digit (UPS `1Z…`, USPS IMpb mod-10, FedEx variants, Amazon `TBA…`).
2. If a direct adapter is configured for that carrier, use it.
3. Otherwise, or on `unsupported` or repeated errors, use the aggregator.

Each adapter has a token-bucket rate limit and a daily call ceiling, and backs off on `429`.

**Cadence** (configurable)

| Status | Check every |
| :--- | :--- |
| `pending`, `info_received` | 6 h |
| `in_transit` | 4 h |
| `out_for_delivery`, `available_for_pickup` | 45 min |
| `exception` | 2 h |
| delivered or archived | stop |
| no new event for 14 days | 24 h; at 30 days set `expired` |

**Notifications** fire on status-class changes only: first tracking data, out for delivery, available for pickup, delivered, exception, expired.

| Channel | Details |
| :--- | :--- |
| Apprise | Per user: targets and events |
| Webhooks | `X-PackageDesk-Signature` HMAC-SHA256 over timestamp + body, retries with backoff for 24 h, delivery log in the UI |
| Pull | `/changes` and MCP `list_changes` |
| Linear | Status comments (§7.3) |

## 7. Intake adapters

### 7.1 Email parsing (0.3)

1. **Trust**:
   - Personal IMAP sources are trusted as the user's own mailbox.
   - Forwarded mail must come from one of the user's verified addresses with DKIM/SPF pass, read from `Authentication-Results` or the webhook provider's verdict.
2. **Candidate filter**: known retailer and carrier senders, keywords.
3. **Rules**: carrier patterns and check digits, plus community-extensible retailer templates, which produce a confidence score.
4. **Optional LLM fallback**:
   - Only when the rules find nothing.
   - The trimmed body goes out, and the reply must match a strict JSON schema.
   - Every number is re-validated by the rules.
5. **Outcome**: confident → auto-add. Otherwise → Suggested queue.
6. **Retention**: keep `message-id`, sender domain, subject and the extracted fields only.

### 7.2 Email sources (0.3)

| Source | How |
| :--- | :--- |
| Personal IMAP | App passwords at first, encrypted at rest with `PD_SECRET_KEY`. IDLE where available, otherwise polling every 10 min. |
| Shared intake mailbox | `intake+<user-code>@domain` plus-addressing, with a random code that can be rotated |
| Raw-email webhook | `POST /v1/intake/email`, signed per source. Examples for Cloudflare Email Workers, Mailgun, Postmark. |

### 7.3 Linear adapter (0.1)

The admin configures an API key, team and labels. The adapter runs as a service client. Agents create an issue labeled `for:packages` whose description holds:

```
AXPKG
carrier: usps | ups | fedex | dhl | amazon | auto
tracking: <TRACKING_NUMBER>
label: <short item description, no addresses>
for: <member handle>          # missing → the house owner
private: no
ref: <order number, or none>
AXFROM <agent name>
```

- **Polling**: outbound only, every 5 min by default.
- **Replies**:
  - `AXPKG-ACK`, then relabel `pkg:tracking`
  - `AXPKG-DUP`
  - `AXPKG-ERR`, then relabel `for:owner`
- **Updates**: `AXPKG-UPDATE` on key transitions, and the issue is set Done on delivery.
- **Masking**: the adapter's comments show **only the carrier and the last 4 characters** of the number.
- **Private packages**: no status comments.
- **Strict parsing**:
  - `carrier` must be one of an enum.
  - `tracking` must match `[A-Z0-9]{8,40}` after normalization.
  - Labels are at most 80 characters.
  - Nothing outside the block is read, and `AXFROM` is informational only.

## 8. Releases

| Release | Scope | Done when |
| :--- | :--- | :--- |
| Phase 0 | Live test of aggregator free tiers (TrackingMore, Ship24, 17TRACK) with real US numbers including Amazon; USPS/UPS/FedEx developer apps and terms | Aggregator chosen |
| 0.1 | Accounts and passkeys, packages, UI, REST, service clients, USPS/UPS/FedEx + aggregator, polling, Apprise, Linear adapter, `/metrics`, Dockerfile, CI | Two weeks of real household use without missed deliveries or duplicate notifications |
| 0.2 | OAuth 2.1, MCP, outbound webhooks, reverse-proxy deployment guide, connected-agents UI | A connector-capable assistant adds and reads a package through MCP unattended |
| 0.3 | IMAP, shared intake mailbox, raw-email webhook, rules + optional LLM, Suggested queue | Forwarded and personal-mailbox emails produce packages or suggestions |

## 9. Data model (SQLite)

```
users            id, handle UNIQUE, display_name, kind(person|house), role(admin|member), created_at, disabled_at
user_emails      user_id, address, verified_at
passkeys         id, user_id, credential_id, public_key, sign_count, created_at, last_used_at
password_auth    user_id, hash, totp_secret_enc, recovery_codes_hash
sessions         id, user_id, expires_at
oauth_clients    id, name, redirect_uris, registered_at
oauth_grants     id, client_id, user_id, scopes, created_at, revoked_at, last_used_at
oauth_tokens     hash, grant_id, kind(access|refresh), expires_at
service_clients  id, name, token_hash, scopes, created_by, created_at, revoked_at, last_used_at
packages         id, carrier, tracking_number, label, owner_user_id, private, status, status_detail, eta,
                 provider, provider_ref, source, source_ref, created_by_client, created_at, last_event_at,
                 last_checked_at, next_check_at, delivered_at, archived_at
                 UNIQUE(carrier, tracking_number) WHERE archived_at IS NULL
package_watchers package_id, user_id
events           id, package_id, occurred_at, status, description, location, hash, received_at
                 UNIQUE(package_id, hash)
change_log       seq, package_id, kind, status, at
suggestions      id, user_id, tracking_number, carrier, label, confidence, source, message_id,
                 sender_domain, created_at, decided_at, decision
mail_sources     id, user_id (null = shared), kind(imap|webhook), settings_enc, last_polled_at
notify_targets   id, user_id, apprise_url_enc, events
webhook_subs     id, owner, url, secret_enc, events, active
deliveries       id, target_kind, target_id, package_id, event_id, status, attempts, sent_at
                 UNIQUE(target_kind, target_id, event_id)
linear_links     package_id, issue_id, last_comment_status
audit_log        at, actor, action, package_id, detail
```

**Statuses**: `pending` → `info_received` → `in_transit` → `out_for_delivery` / `available_for_pickup` → `delivered`, with side states `exception`, `expired` and `unknown`.

## 10. Configuration

Secrets come from env. Everything else is set in the admin UI.

```
PD_BASE_URL=https://packages.example.com
PD_SECRET_KEY=<32+ random bytes>      # encrypts stored credentials; back it up separately
PD_TRUST_PROXY=<reverse proxy CIDR>
TZ=<IANA time zone>
USPS_CLIENT_ID= / USPS_CLIENT_SECRET=
UPS_CLIENT_ID= / UPS_CLIENT_SECRET=
FEDEX_API_KEY= / FEDEX_SECRET_KEY=
AGGREGATOR= / AGGREGATOR_API_KEY=
LLM_BASE_URL= / LLM_API_KEY= / LLM_MODEL=   # optional
APPRISE_API_URL=http://apprise:8000         # optional
```

The app writes a nightly SQLite `.backup` copy into `/data/backup/` (keeps 7), so file-level backup tools always catch a consistent copy.
