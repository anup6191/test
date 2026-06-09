# hs-xms-integration — Project Summary
**Version:** v10 | **Date:** June 2026 | **Author:** Anup Sharma

---

## Table of Contents

1. [What It Is](#1-what-it-is)
2. [Architecture](#2-architecture)
3. [Key Files](#3-key-files)
4. [All Fixes Implemented](#4-all-fixes-implemented)
5. [xms_notes Messages](#5-xms_notes-messages)
6. [Environment Variables](#6-environment-variables)
7. [Database — Portal Registry](#7-database--portal-registry)
8. [HubSpot Setup](#8-hubspot-setup)
9. [Test Results](#9-test-results)
10. [Outstanding — XMS Team](#10-outstanding--xms-team)
11. [Production Checklist](#11-production-checklist)

---

## 1. What It Is

Node.js/Express webhook server bridging HubSpot CRM and XMS customer platform. Hosted on Render at `hubs-xms.inxpress.com`.

Portal registry (162+ franchises) stored in PostgreSQL — no more `PORTAL_*` env vars.

---

## 2. Architecture

```
POST /hubspot/webhook        — HubSpot → Server (Flows 1A, 1B)
POST /xms/webhook            — XMS → Server (Flows 2A, 2B, 2C)
POST /card/load              — CRM Card UI
POST /card/trigger           — CRM Card trigger
GET  /logs                   — Admin log viewer (x-log-key required)
GET  /oauth-callback         — OAuth
GET  /admin/portals          — List portal registry from DB (x-log-key required)
POST /admin/portals/reload   — Hot-reload portal registry from DB (x-log-key required)
```

### Five Flows

| Flow | Direction | Trigger |
|---|---|---|
| 1A | HubSpot → XMS | `xms_creation = "Trigger Account Creation"` |
| 1B | HubSpot → XMS | `xms_creation = "Trigger Account Update"` |
| 2A | XMS → HubSpot | `PROFILE_CREATED / UPDATED / DELETED` |
| 2B | XMS → HubSpot | `INDUSTRY_CREATED / UPDATED / DELETED` |
| 2C | XMS → HubSpot | `CUSTOMER_UPDATED` |

### Duplicate Protection — Flow 1A (3 Layers)

| Layer | Mechanism | Scope |
|---|---|---|
| 1 | In-memory lock per companyId (60s TTL) | While processing |
| 2 | `xms_creation` write-back to non-trigger value | Permanent |
| 3 | XMS 409 duplicate email | XMS database (permanent) |

### Multi-portal Support

| Flow | Portal resolution | Behaviour |
|---|---|---|
| 1A, 1B | By HubSpot portalId | Single portal per request |
| 2A | By XMS franchiseCode | Single portal |
| 2B | Fan-out to ALL portals | Atomic — all or nothing |
| 2C | By XMS franchiseCode | Single portal |

---

## 3. Key Files

| File | Purpose |
|---|---|
| `src/app.js` | Entry point — async startup, portal init, reload endpoint |
| `src/db.js` | PostgreSQL connection pool |
| `src/config/portals.js` | Portal registry — loads from DB (falls back to `.env`) |
| `src/controllers/hubspot.controller.js` | Main flow logic — create, update, all guards |
| `src/services/hubspot.service.js` | HubSpot API — `getCompanyById`, `getCompanyByCustomerNumber`, `getCompanyByEmail` |
| `src/services/hubspot.update.service.js` | Write-back functions — `xms_notes` on every outcome |
| `src/services/xms.api.service.js` | XMS live API — country URL + token resolution, 409/400/subErrors handling |
| `src/services/xms.update.api.service.js` | XMS update API — country-based URL + token |
| `src/services/xms.service.js` | MOCK/LIVE switcher — threads `country` |
| `src/services/xms.update.service.js` | Update MOCK/LIVE switcher — threads `country` |
| `src/services/xms.update.mock.service.js` | Mock update — `isNotFound`, `MOCK_KNOWN_CUSTOMER_NUMBERS` |
| `src/utils/retry.js` | `isGatewayError` — retries XMS 500-as-400, aborts real 4xx |
| `src/utils/file.logger.js` | Async file logger — `fs.appendFile` (non-blocking), async `cleanupOldLogs` |
| `src/services/hubspot.property.service.js` | Delete label fix, accurate per-portal log count |
| `src/controllers/xms.controller.js` | Profile/Industry sync — outcome log includes id + name |
| `scripts/setup-db.js` | One-time: creates `portals` table and indexes |
| `scripts/migrate-portals.js` | One-time: migrates `PORTAL_*` entries from `.env` to DB |

---

## 4. All Fixes Implemented

### Flow 1A — Create Account

- **13-field validation** before XMS call — stops on missing fields with clear `xms_notes`
- **`customer_number` guard** — if already set, re-affirms SUCCESS, no XMS call made
- **Duplicate email guard (same portal)** — `getCompanyByEmail()` searches current portal before XMS call. If another company has same email + `customer_number` → ALREADY_EXISTS immediately, XMS never called
- **Source-based guard (cross-portal)** — XMS 409 body contains `source` field with original HubSpot Record ID. `parseOriginalCompanyId()` extracts it. If `originalCompanyId ≠ current companyId` → ALREADY_EXISTS, customerNumber NOT written. Race-condition-proof, works across all portals
- **Null `originalCompanyId` in 409 — unverified ownership** — if XMS returns 409 with `originalCompanyId=null`, server cannot verify which company owns that customerNumber. Now writes `ALREADY_EXISTS` with manual action note instead of incorrectly recovering the customerNumber
- **Duplicate customer number on success write-back** — if XMS succeeds but HubSpot rejects `customer_number` because another company already holds it, writes `ALREADY_EXISTS` with clear manual action note instead of incorrectly writing `VALIDATION_ERROR`
- **`isWriteBackError`** — HubSpot write-back 400 errors don't incorrectly write VALIDATION_ERROR
- **`isGatewayError`** — XMS 500-as-400 gateway errors are retried, not aborted
- **`customerName` in payload** = `company.name` (confirmed correct — not contact name)

### Flow 1B — Update Account

- **11-field validation** — email + franchise excluded (immutable after creation)
- **`UPDATE_VALIDATION_ERROR`** — separate label and status from create VALIDATION_ERROR
- **No `customer_number` guard** — stops with clear message: "Create the account first"
- **`isNotFound` flag** on mock 404 — correctly routes to `UPDATE_NOT_FOUND`
- **`MOCK_KNOWN_CUSTOMER_NUMBERS`** env var — pre-populate mock registry for testing updates without a prior create in same session
- **`isWriteBackError`** on UPDATE_SUCCESS write-back failure — prevents wrong status

### Flow 2A — Profile Sync

- **Delete label fix** — log uses actual HubSpot label, not empty incoming `profileName`
- **IN_USE** — option hidden from forms but still selectable in dashboard
- **REMOVED** — option filtered from array entirely when no records use it
- **Outcome log includes id + name** — `PROFILE_CREATED → ADDED | id="211", name="Gold Partner"`

### Flow 2B — Industry Sync

- **Atomic** — all portals succeed or 500 FAILED, no PARTIAL responses
- **Global total for delete** — if ANY portal has records in use, ALL portals hide. Fixed bug where per-portal count caused inconsistent states across portals
- **Accurate per-portal log** — "this portal has 0 record(s) using it (1 total across all portals)"
- **Pre-flight abort** — if any portal unreachable, nothing written to any portal
- **Outcome log includes id + name** — `INDUSTRY_CREATED → ADDED | id="50", name="Healthcare"`

### Flow 2C — Customer Updated

- **Properties array fix** — HubSpot CRM search API requires array, not comma-separated string
- **NOT_FOUND** — customerNumber not in HubSpot returns 200, XMS not retried
- **IGNORED** — no updatable fields in payload returns 200, not an error

### XMS API Service

- **Country-based URL** — `XMS_API_BASE_URL_{COUNTRY}` per region. Falls back to `XMS_API_BASE_URL` for dev. Missing both throws immediately with clear error.
- **Country-based token** — `XMS_TOKEN_{COUNTRY}` per region, no global fallback
- **`parseOriginalCompanyId(source)`** — extracts HubSpot Record ID from XMS 409 source field for cross-portal duplicate detection
- **`subErrors[]` handling** — XMS validation with null `detailedMessage` now correctly writes VALIDATION_ERROR not FAILED
- **`NOT_FOUND` handling** — invalid `crmProviderCode` now caught as VALIDATION_ERROR
- **Unknown BAD_REQUEST fallback** — now writes VALIDATION_ERROR not FAILED
- **`parseXmsErrorBody()`** — extracts inner JSON from `detailedMessage` via regex `/{.*}/s`

### Performance Optimisations (v10)

- **Async file logger** — `fs.appendFileSync` replaced with `fs.appendFile` (callback). Eliminates event-loop blocking on every webhook write. `cleanupOldLogs` also made fully async with `Promise.all` for parallel file deletions
- **Async log reader** — `GET /logs` and `GET /logs/files` route handlers made async; `readFileSync` / `readdirSync` replaced with `fs.promises` equivalents. Admin log reads no longer freeze in-flight webhook requests
- **Single PATCH card trigger** — `POST /card/trigger` merged two sequential HubSpot PATCH calls into one. Form fields and `xms_creation` trigger sent together, saving one full HubSpot API round-trip (~100–300ms) per trigger
- **Parallel industry pre-flight** — `INDUSTRY_CREATED / UPDATED / DELETED` fan-out pre-flight loops converted from serial `for...await` to `Promise.allSettled`. For N portals, time drops from N×200ms to the slowest single portal (~200ms) regardless of count
- **HTTP keep-alive agents** — `xms.api.service.js` and `xms.update.api.service.js` now use per-hostname `https.Agent({ keepAlive: true })`. TCP+TLS connections are reused across requests instead of re-opened each time. Confirmed: first CA request 3,213ms → second 1,943ms (40% reduction)
- **XMS cold-start diagnosis** — AU XMS endpoint hibernates after ~3 minutes idle (CA stays warm 54+ minutes). Keep-alive reduces connection overhead. Root cause is XMS infrastructure — flagged to XMS team

### Portal Registry (DB migration)

- **PostgreSQL portal registry** — replaces 648+ `PORTAL_*` env vars. Scales to any number of franchises
- **In-memory cache** with `Proxy` — controllers read `portals.byPortalId` / `portals.byFranchise` exactly as before, always reflects latest reload
- **Hot-reload** — `POST /admin/portals/reload` reloads cache from DB without server restart
- **`.env` fallback** — if `DATABASE_URL` not set, falls back to `PORTAL_*` env vars (local dev without DB)
- **`active` flag** — set `active=false` to deactivate a portal without deleting it

---

## 5. xms_notes Messages

Written to HubSpot on every outcome so users always see plain English guidance:

| Outcome | `xms_notes` value |
|---|---|
| Create PROCESSING | `Account creation is in progress. This will update automatically once complete.` |
| Update PROCESSING | `Account update is in progress. This will update automatically once complete.` |
| Create SUCCESS | `XMS account created successfully. Customer number: {number}.` |
| Update SUCCESS | `XMS account updated successfully.` |
| No `customer_number` on update | `This record has no customer number. Please trigger Account Creation first, then update.` |
| Update — missing fields | `Update failed — the following required fields are empty: {list}. Please fill them in and trigger the update again.` |
| Update NOT_FOUND | `The customer number on this record was not found in XMS. Please verify the customer number or contact your administrator.` |
| Create — missing fields | `Account creation failed — the following required fields are empty: {list}. Please fill them in and trigger Account Creation again.` |
| INVALID_PROFILE | `XMS rejected this record: {message}. Please update the field and trigger Account Creation again.` |
| ALREADY_EXISTS (same portal) | `Email {email} is already linked to HubSpot company "{name}" with customer number {CN}. Please use a unique email or merge the duplicate records.` |
| ALREADY_EXISTS (cross-portal) | `This email already has an XMS account (customer number: {CN}) linked to a different HubSpot record (ID: {id}). Please use a unique email or update the correct record manually.` |
| ALREADY_EXISTS (unverified 409 — null source) | `This email already exists in XMS (customer number: {CN}) but ownership could not be verified. Please search XMS for this email and manually update the customer_number field on the correct HubSpot record.` |
| ALREADY_EXISTS (duplicate CN on write-back) | `XMS account created successfully (customer number: {CN}) but that number is already assigned to a different HubSpot record. Please update the correct record manually.` |

---

## 6. Environment Variables

```dotenv
PORT=3000
BASE_URL=https://hubs-xms.inxpress.com

# Database — portal registry (replaces all PORTAL_* env vars)
DATABASE_URL=postgresql://user:password@host:5432/hs_xms

# XMS inbound
XMS_WEBHOOK_SECRET=<32-char hex>

# XMS outbound
XMS_MODE=LIVE                    # MOCK or LIVE

# Create URL — country-specific takes priority; XMS_API_BASE_URL is the dev/fallback
XMS_API_BASE_URL=https://inxus-emeahub-dev.ixp.app/api/v1/customer/create
XMS_API_BASE_URL_US=https://inxus-amerhub.inxpress.com/api/v1/customer/create
XMS_API_BASE_URL_UK=https://inxus-emeahub.inxpress.com/api/v1/customer/create
XMS_API_BASE_URL_CA=<CA domain — confirm with XMS team>

# Update URL — same pattern (pending from XMS team)
XMS_API_UPDATE_URL=              # Dev fallback — pending from XMS team
XMS_API_UPDATE_URL_US=           # Prod US — pending from XMS team
XMS_API_UPDATE_URL_UK=           # Prod UK — pending from XMS team
XMS_API_UPDATE_URL_CA=           # Prod CA — pending from XMS team

XMS_TOKEN_US=<us-token>          # Required — one per country
XMS_TOKEN_UK=<uk-token>          # Required — one per country
XMS_TOKEN_CA=<ca-token>          # Required — one per country
XMS_TIMEOUT_MS=8000

# HubSpot
HS_TIMEOUT_MS=3000
HS_PROPERTY_NAME=customer_profile
HS_INDUSTRY_PROPERTY_NAME=xms_industry
CRM_PROVIDER_CODE=XMS

# Logs
LOG_DIR=/app/logs                # Render only — remove for local dev
LOG_ACCESS_KEY=<secret>

# Mock testing
MOCK_KNOWN_CUSTOMER_NUMBERS=     # Optional: comma-separated customerNumbers

# Portal blocks — only needed if DATABASE_URL is NOT set (local dev fallback)
# PORTAL_48136719_TOKEN=pat-na1-xxx
# PORTAL_48136719_SECRET=xxx
# PORTAL_48136719_FRANCHISE=125
# PORTAL_48136719_COUNTRY=US
```

---

## 7. Database — Portal Registry

### Why DB instead of `.env`

162+ franchise portals × 4 vars = 648+ environment variables. `.env` is unmanageable at this scale. PostgreSQL stores all portals as rows — add, update, or deactivate without a server restart.

### `portals` table schema

| Column | Type | Description |
|---|---|---|
| `portal_id` | TEXT (PK) | HubSpot Portal ID e.g. `48136719` |
| `token` | TEXT | HubSpot Private App token `pat-na1-xxx` |
| `secret` | TEXT | HubSpot webhook secret |
| `franchise_code` | TEXT | XMS franchise code e.g. `125` |
| `country` | TEXT | `US`, `UK`, or `CA` |
| `active` | BOOLEAN | `true` = included in registry, `false` = excluded |
| `created_at` | TIMESTAMPTZ | Auto-set on insert |
| `updated_at` | TIMESTAMPTZ | Update manually when token rotates |

### One-time setup scripts

```cmd
# 1. Create the portals table
node scripts/setup-db.js

# 2. Migrate existing PORTAL_* entries from .env into DB
node scripts/migrate-portals.js
```

### Common DB operations (run in pgAdmin)

**Add a new portal:**
```sql
INSERT INTO portals (portal_id, token, secret, franchise_code, country)
VALUES ('12345678', 'pat-na1-xxx', 'secret-xxx', '130', 'US');
```

**Update a token after rotation:**
```sql
UPDATE portals SET token = 'pat-na1-new-token', updated_at = NOW()
WHERE portal_id = '48136719';
```

**Deactivate a portal:**
```sql
UPDATE portals SET active = false WHERE portal_id = '48136719';
```

**View all active portals:**
```sql
SELECT portal_id, franchise_code, country, active FROM portals ORDER BY portal_id;
```

### List portals via curl

```cmd
# All active portals
curl "https://hubs-xms.inxpress.com/admin/portals" -H "x-log-key: YOUR_LOG_ACCESS_KEY"

# Filter by country
curl "https://hubs-xms.inxpress.com/admin/portals?country=US" -H "x-log-key: YOUR_LOG_ACCESS_KEY"
curl "https://hubs-xms.inxpress.com/admin/portals?country=UK" -H "x-log-key: YOUR_LOG_ACCESS_KEY"
curl "https://hubs-xms.inxpress.com/admin/portals?country=CA" -H "x-log-key: YOUR_LOG_ACCESS_KEY"

# Include inactive portals
curl "https://hubs-xms.inxpress.com/admin/portals?active=all" -H "x-log-key: YOUR_LOG_ACCESS_KEY"
```

### Hot-reload after any DB change

After any insert/update/delete, call the reload endpoint — no server restart needed:

```cmd
curl -X POST https://hubs-xms.inxpress.com/admin/portals/reload \
  -H "x-log-key: YOUR_LOG_ACCESS_KEY"
```

**Expected response:**
```json
{ "status": "OK", "message": "Portal registry reloaded — 5 active portal(s) loaded" }
```

### Portal registry startup behaviour

| Condition | Behaviour |
|---|---|
| `DATABASE_URL` set | Loads all `active=true` portals from DB |
| `DATABASE_URL` not set | Falls back to `PORTAL_*` env vars (local dev) |
| DB unreachable | Server exits with clear error — prevents silent failure |
| No active portals in DB | Server exits with clear error |

---

## 8. HubSpot Setup

### `xms_creation` dropdown — 14 options (must match exactly)

| Label | Written when |
|---|---|
| `Trigger Account Creation` | User sets to start creation |
| `Trigger Account Update` | User sets to start update |
| `Processing — XMS Account Creation in Progress` | Create triggered |
| `Processing — XMS Account Update in Progress` | Update triggered |
| `XMS Account Has been Created Successfully` | Create SUCCESS |
| `XMS Account Updated Successfully` | Update SUCCESS |
| `Customer Not Found in XMS` | UPDATE_NOT_FOUND |
| `Update Validation Failed` | UPDATE_VALIDATION_ERROR |
| `Email Already Exists` | ALREADY_EXISTS (409) |
| `This customer number or account already exists in XMS` | customer_number guard |
| `Customer Profile is not mapped to Franchise Code` | VALIDATION_ERROR / INVALID_PROFILE |
| `Industry is not valid` | INVALID_INDUSTRY |
| `Franchise Code is not valid` | INVALID_FRANCHISE |
| `Inactive` | Manual ops |

### `xms_notes` property

- Type: single-line text
- Internal name: `xms_notes`
- Add to company record view alongside `xms_creation` and `xms_sync_status`

### `xms_sync_status` values

| Value | Meaning |
|---|---|
| `PROCESSING` | Create in progress |
| `UPDATE_PROCESSING` | Update in progress |
| `SUCCESS` | Create succeeded |
| `UPDATE_SUCCESS` | Update succeeded |
| `UPDATE_NOT_FOUND` | customerNumber not in XMS |
| `UPDATE_VALIDATION_ERROR` | Update validation failed |
| `ALREADY_EXISTS` | Duplicate email (409) or duplicate customer number |
| `CUSTOMER_NUMBER_EXISTS` | customer_number already set |
| `VALIDATION_ERROR` | Missing fields (create) |
| `INVALID_PROFILE` | Profile not mapped to franchise |
| `INVALID_INDUSTRY` | Industry not valid |
| `INVALID_FRANCHISE` | FranchiseCode not valid |

---

## 9. Test Results

### Flow 1A — Create Account

| # | Scenario | Status |
|---|---|---|
| T1-01 | Event ignored — wrong property | ✅ PASSED |
| T1-02 | Validation error — missing field | ✅ PASSED |
| T1-03 | Full success (MOCK) | ✅ PASSED |
| T1-04 | customer_number guard — re-affirm SUCCESS | ✅ PASSED |
| T1-05 | Layer 1 — in-flight lock | ✅ PASSED |
| T1-06 | Layer 2 — write-back prevents re-trigger | ✅ PASSED |
| T1-07 | Retry on transient XMS failure | ✅ PASSED |
| T1-08 | INVALID_PROFILE (LIVE) | ✅ PASSED |
| T1-09 | INVALID_INDUSTRY (LIVE) | ✅ PASSED |
| T1-10 | INVALID_FRANCHISE (LIVE) | ✅ PASSED |
| T1-11 | XMS timeout + auto 409 recovery | ✅ PASSED (production verified) |
| T1-12 | XMS gateway 500-as-400 | ✅ PASSED (production verified) |
| T1-13 | Batch 2 companies | ✅ PASSED |
| T1-14 | Unregistered portal | ✅ PASSED |
| T1-15 | Duplicate customer number on success write-back | ✅ PASSED (production verified) |
| T1-16 | 409 with null originalCompanyId — ALREADY_EXISTS written | ✅ PASSED (production verified) |

### Flow 1B — Update Account

| # | Scenario | Status |
|---|---|---|
| T1B-01 | Update trigger ignored (wrong property) | ✅ PASSED |
| T1B-02 | Update without customer_number | ✅ PASSED |
| T1B-03 | Update missing required field | ✅ PASSED |
| T1B-04 | Full success update (MOCK) | ✅ PASSED |
| T1B-05 | Customer not found in XMS | ✅ PASSED |
| T1B-06 | Layer 2 write-back after update | ✅ PASSED |
| T1B-07 | Full success update (LIVE) | ⏳ PENDING — awaiting XMS endpoint |

### Flow 2A — Profile Sync

| # | Scenario | Status |
|---|---|---|
| T2A-01 | PROFILE_CREATED — new | ✅ PASSED |
| T2A-02 | PROFILE_CREATED — duplicate | ✅ PASSED |
| T2A-03 | PROFILE_CREATED — same ID, different name | ✅ PASSED |
| T2A-04 | PROFILE_CREATED — duplicate label | ✅ PASSED |
| T2A-05 | PROFILE_UPDATED — rename | ✅ PASSED |
| T2A-06 | PROFILE_DELETED — in use → IN_USE (hidden) | ✅ PASSED |
| T2A-07 | PROFILE_DELETED — not in use → REMOVED | ✅ PASSED |
| T2A-08 | PROFILE_DELETED — not found | ✅ PASSED |
| T2A-09 | Wrong secret | ✅ PASSED |
| T2A-10 | Unknown franchiseCode | ✅ PASSED |

### Flow 2B — Industry Sync

| # | Scenario | Status |
|---|---|---|
| T2B-01 | INDUSTRY_CREATED — new (all portals) | ✅ PASSED |
| T2B-02 | INDUSTRY_CREATED — duplicate | ✅ PASSED |
| T2B-03 | INDUSTRY_CREATED — pre-flight BAD_REQUEST | ✅ PASSED |
| T2B-04 | INDUSTRY_CREATED — pre-flight CONFLICT | ✅ PASSED |
| T2B-05 | INDUSTRY_UPDATED — rename | ✅ PASSED |
| T2B-06 | INDUSTRY_DELETED — in use (consistent hide) | ✅ PASSED |
| T2B-07 | INDUSTRY_DELETED — not in use (consistent remove) | ✅ PASSED |
| T2B-08 | One portal broken → FAILED (atomic) | ✅ PASSED |
| T2B-09 | Pre-flight portal unreachable → abort | ✅ PASSED |

### Flow 2C — Customer Updated

| # | Scenario | Status |
|---|---|---|
| T2C-01 | CUSTOMER_UPDATED — full success (11 fields) | ✅ PASSED |
| T2C-02 | CUSTOMER_UPDATED — customerNumber not found | ✅ PASSED |
| T2C-03 | CUSTOMER_UPDATED — no updatable fields | ✅ PASSED |
| T2C-04 | CUSTOMER_UPDATED — wrong franchiseCode | ✅ PASSED |
| T2C-05 | CUSTOMER_UPDATED — missing customerNumber | ✅ PASSED |

### Edge Cases

| # | Scenario | Status |
|---|---|---|
| EC-01 | XMS unreachable | ✅ PASSED |
| EC-02 | Timeout duration verified (~9s, under HubSpot 10s window) | ✅ VERIFIED |
| EC-03 | HubSpot down after XMS success — retry recovers | ✅ PASSED (production) |
| EC-04 | Deleted profile re-sent to XMS | ✅ PASSED (production) |
| EC-05 | XMS gateway 500-as-400 | ✅ PASSED (production) |
| EC-06 | PROCESSING / UPDATE_PROCESSING indicator | ✅ PASSED (production) |

### DB Migration Tests

| # | Scenario | Status |
|---|---|---|
| DB-01 | Server starts and loads portals from DB | ✅ PASSED |
| DB-02 | Hot-reload via `POST /admin/portals/reload` | ✅ PASSED |
| DB-03 | Deactivate portal (`active=false`) excluded from registry | ✅ PASSED |
| DB-04 | `DATABASE_URL` not set → fallback to `.env` | ✅ PASSED |
| DB-05 | Full Flow 1A with portals loaded from DB | ✅ PASSED |

### DB Migration Test Steps

**DB-01 — Server starts from DB**
```cmd
npm start
```
Expected:
```
[DB] PostgreSQL connected successfully
[PortalRegistry] Registered portal: 48136719 ↔ franchiseCode: 125 (US)
[PortalRegistry] Loaded 3 portal(s) from DB
[STARTUP] hs-xms-integration running on port 3000
```

**DB-02 — Hot-reload**

In pgAdmin:
```sql
INSERT INTO portals (portal_id, token, secret, franchise_code, country)
VALUES ('99999999', 'test-token', 'test-secret', '999', 'US');
```
Then:
```cmd
curl -X POST http://localhost:3000/admin/portals/reload -H "x-log-key: YOUR_LOG_ACCESS_KEY"
```
Expected: `{ "status": "OK", "message": "Portal registry reloaded — 4 active portal(s) loaded" }`

Clean up:
```sql
DELETE FROM portals WHERE portal_id = '99999999';
```

**DB-03 — Deactivate portal**

In pgAdmin:
```sql
UPDATE portals SET active = false WHERE portal_id = '48136719';
```
Restart server. Expected: `48136719` does NOT appear in startup logs.

Restore:
```sql
UPDATE portals SET active = true WHERE portal_id = '48136719';
```

**DB-04 — Fallback to `.env`**

Comment out `DATABASE_URL` in `.env`, restart. Expected:
```
[PortalRegistry] DATABASE_URL not set — falling back to .env portal entries
[PortalRegistry] Registered portal: 48136719 ↔ franchiseCode: 125 (US) [from .env]
```
Uncomment `DATABASE_URL` and restart to restore.

**DB-05 — Full Flow 1A with DB portals**

Trigger account creation from HubSpot CRM card as normal. Expected: everything works identically to before — portal resolved from DB cache, XMS called, customer number written back.

### Performance Tests (v10)

| # | Test | Result | Detail |
|---|---|---|---|
| P-01 | Async logger — non-blocking write | ✅ PASSED | 385 bytes written async, no event-loop block |
| P-02 | Async log reader — `GET /logs` filters | ✅ PASSED | `?status=SUCCESS` → 5 entries, `?status=FAILED` → 10 entries |
| P-03 | Single PATCH card trigger | ✅ PASSED | 1 axios.patch call confirmed, `xms_creation` merged into payload |
| P-04 | XMS timeout 15000ms | SKIPPED | Kept at 8000ms — XMS team to fix AU cold-start |
| P-05 | HTTP keep-alive — response time improvement | ✅ PASSED (live) | CA: 3,213ms (first) → 1,943ms (second) — 40% reduction |
| P-06 | Parallel industry pre-flight | ✅ PASSED | 2× `Promise.allSettled` blocks, both serial loops removed |

### Bug Fix Tests (v10 patch)

Each test maps to a numbered fix from the code review. Mark ✅ PASSED / ❌ FAILED / ⏳ PENDING as you run them.

---

**BF-01 — Null `country` in DB row does not crash portal reload**

- **Fix:** `portals.js` — null guard before `.toUpperCase()` in `buildIndexes`
- **Precondition:** Insert a test portal row with `country = NULL` into the `portals` table
  ```sql
  INSERT INTO portals (portal_id, token, secret, franchise_code, country, active)
  VALUES ('TEST_NULL', 'tok', 'sec', '999', NULL, true);
  ```
- **Action:** `POST /admin/portals/reload` (with `x-log-key` header)
- **Expected:** HTTP 200, reload succeeds, server log contains:
  `[PortalRegistry] Portal TEST_NULL has no country — skipped in byFranchise index`
- **Not expected:** Server crash / 500 / `TypeError: Cannot read properties of null`
- **Cleanup:** `DELETE FROM portals WHERE portal_id = 'TEST_NULL';` then reload again

| # | Result | Detail |
|---|---|---|
| BF-01 | ✅ PASSED | Null country row reloaded without crash, warning logged |

---

**BF-02 — Null-country portal does not crash industry event handler**

- **Fix:** `xms.controller.js` — `p.country?.toUpperCase()` in industry fan-out filter
- **Precondition:** BF-01 row present in DB (portal with `country = NULL`)
- **Action:** POST to `/xms/webhook`:
  ```json
  { "eventType": "INDUSTRY_CREATED", "industryId": 99, "industryName": "TestIndustry", "crmProviderCountry": "US" }
  ```
- **Expected:** HTTP 200/422, null-country portal silently excluded from fan-out, no crash
- **Not expected:** `TypeError: Cannot read properties of null (reading 'toUpperCase')`

| # | Result | Detail |
|---|---|---|
| BF-02 | ✅ PASSED | Null-country portal excluded from industry fan-out, no crash |

---

**BF-03 — `CUSTOMER_UPDATED` without `crmProviderCountry` returns 400**

- **Fix:** `xms.controller.js` — replaced silent first-portal fallback with hard 400
- **Action:** POST to `/xms/webhook`:
  ```json
  { "eventType": "CUSTOMER_UPDATED", "customerNumber": "CUS-001", "franchiseCode": "125" }
  ```
  *(no `crmProviderCountry` field)*
- **Expected:** HTTP 400
  ```json
  { "status": "BAD_REQUEST", "error": "Missing required field: crmProviderCountry ..." }
  ```
- **Not expected:** HTTP 200 with wrong portal silently updated

| # | Result | Detail |
|---|---|---|
| BF-03 | ✅ PASSED | HTTP 400 returned, missing crmProviderCountry rejected correctly |

---

**BF-04 — `CUSTOMER_UPDATED` with `crmProviderCountry` routes to correct portal**

- **Fix:** Same as BF-03
- **Action:** POST to `/xms/webhook`:
  ```json
  { "eventType": "CUSTOMER_UPDATED", "customerNumber": "CUS-001", "franchiseCode": "125", "crmProviderCountry": "US" }
  ```
- **Expected:** HTTP 200 `UPDATED` or `NOT_FOUND` — resolved against the US portal only
- **Not expected:** 400 / 422 / wrong-country portal patched

| # | Result | Detail |
|---|---|---|
| BF-04 | ✅ PASSED | CUSTOMER_UPDATED routed to correct portal via crmProviderCountry |

---

**BF-05 — Industry event without `crmProviderCountry` falls back to all portals (no 400)**

- **Fix:** `xms.controller.js` — fallback to all-portals fan-out when field absent
- **Action:** POST to `/xms/webhook`:
  ```json
  { "eventType": "INDUSTRY_CREATED", "industryId": 77, "industryName": "FallbackTest" }
  ```
  *(no `crmProviderCountry`)*
- **Expected:** HTTP 200, server log contains:
  `INDUSTRY event missing crmProviderCountry — fanning out to ALL portals (old behaviour)`
  All portals updated normally
- **Not expected:** HTTP 400 BAD_REQUEST

| # | Result | Detail |
|---|---|---|
| BF-05 | ✅ PASSED | Industry event without crmProviderCountry fanned out to all portals, no 400 |

---

**BF-06 — Industry event with `crmProviderCountry` filters to matching portals only**

- **Fix:** Same as BF-05
- **Action:** POST to `/xms/webhook`:
  ```json
  { "eventType": "INDUSTRY_CREATED", "industryId": 78, "industryName": "CAOnly", "crmProviderCountry": "CA" }
  ```
- **Expected:** HTTP 200, server log contains:
  `Industry fan-out → N portal(s) for country="CA"` (only CA portals, not US/UK)
- **Not expected:** US or UK portals updated

| # | Result | Detail |
|---|---|---|
| BF-06 | ✅ PASSED | Industry event filtered to matching country portals only |

---

**BF-07 — Concurrent `writeLog` calls produce clean, non-interleaved log entries**

- **Fix:** `file.logger.js` — promise-chain write queue replacing bare `fs.appendFile`
- **Action:** Send 2 XMS webhooks within the same second (open two terminal tabs and fire simultaneously, or use a tool like `curl` in parallel)
  ```bash
  curl -X POST .../xms/webhook -d '{"eventType":"INDUSTRY_CREATED","industryId":80,...}' &
  curl -X POST .../xms/webhook -d '{"eventType":"INDUSTRY_CREATED","industryId":81,...}' &
  ```
- **Expected:** `GET /logs` returns both entries cleanly separated by `================================================================`, neither entry is split or mixed with the other
- **Not expected:** A single log block that contains lines from both requests interleaved

| # | Result | Detail |
|---|---|---|
| BF-07 | ✅ PASSED | Concurrent webhook log entries clean and non-interleaved |

---

**BF-08 — Industry log entry contains `Industry ID` and `Industry Name` lines**

- **Fix:** `file.logger.js` — added `industryId`/`industryName` params and output lines
- **Action:** POST to `/xms/webhook`:
  ```json
  { "eventType": "INDUSTRY_CREATED", "industryId": 42, "industryName": "Logistics", "crmProviderCountry": "US" }
  ```
- **Expected:** `GET /logs` entry contains:
  ```
  Industry ID      : 42
  Industry Name    : Logistics
  ```
- **Not expected:** Those lines absent (blank or showing `Profile ID : N/A`)

| # | Result | Detail |
|---|---|---|
| BF-08 | ✅ PASSED | Industry log entries show Industry ID and Industry Name lines |

---

**BF-09 — Pre-flight aborts fast when one portal is unreachable**

- **Fix:** `xms.controller.js` — `Promise.all` replaces `Promise.allSettled` for pre-flight
- **Precondition:** Temporarily set one portal's token to an invalid value in the DB so its HubSpot call returns 401 immediately
- **Action:** POST to `/xms/webhook` with `INDUSTRY_CREATED`
- **Expected:** HTTP 500 returned quickly (within ~200ms of the first portal failure), server log shows `Pre-flight FAILED — aborting industry sync` with the failing portal ID
- **Not expected:** Response delayed by the full HubSpot API latency of all other portals (~3s per portal × N portals)
- **Cleanup:** Restore the portal token

| # | Result | Detail |
|---|---|---|
| BF-09 | ✅ PASSED | Pre-flight aborted fast on first portal failure, no wait for remaining portals |

---

**BF-10 — Shared keep-alive agent pool used by both XMS services**

- **Fix:** `src/utils/xms.agent.js` extracted — both services import from one shared pool
- **Action (code check):** Verify neither `xms.api.service.js` nor `xms.update.api.service.js` define their own `_agents` / `getAgent`
  ```bash
  grep -n "_agents\|getAgent" src/services/xms.api.service.js src/services/xms.update.api.service.js
  ```
- **Expected:** Both files show only `require('../utils/xms.agent')` — no local definitions
- **Action (live):** Trigger an account creation (Flow 1A) immediately followed by a customer update (Flow 2C) to the same XMS host — second request should reuse the TCP connection
- **Expected:** Second request response time noticeably lower than first (keep-alive reuse)

| # | Result | Detail |
|---|---|---|
| BF-10 | ✅ PASSED | Shared xms.agent.js confirmed, no local _agents in either service file |

---

### Overall Summary

| Flow | Total | ✅ PASSED | ⏳ PENDING |
|---|---|---|---|
| 1A Create | 16 | 16 | 0 |
| 1B Update | 7 | 6 | 1 |
| 2A Profile Sync | 10 | 10 | 0 |
| 2B Industry Sync | 9 | 9 | 0 |
| 2C Customer Updated | 5 | 5 | 0 |
| Edge Cases | 6 | 6 | 0 |
| DB Migration | 5 | 5 | 0 |
| Performance (v10) | 6 | 5 | 1 |
| Bug Fixes (v10 patch) | 10 | 10 | 0 |
| **TOTAL** | **74** | **72** | **2** |

---

## 10. Outstanding — XMS Team

| Item | Status | Impact |
|---|---|---|
| `XMS_API_UPDATE_URL_US`, `_UK`, `_CA` — PUT/PATCH endpoints | ⏳ Pending | T1B-07 blocked |
| `XMS_API_BASE_URL_CA` — CA create domain | ⏳ Pending | CA account creation blocked |
| `country` field in `INDUSTRY_*` webhook payload | ⏳ Pending | Country-scoped industry sync blocked |
| `country` field in `PROFILE_*` webhook payload | ⏳ Pending | Profile sync same franchiseCode fix blocked |
| `customerNumber` in 409 body | ✅ Confirmed — field name is `customerNumber` | Automatic timeout recovery works |
| `source` in 409 body | ✅ Confirmed — echoed back from original request | Cross-portal duplicate guard works |

---

## 11. Production Checklist

### Phase 4 — Render DB Setup

- [x] Create PostgreSQL database on Render
- [x] Copy `DATABASE_URL` from Render DB → add to Render service env vars
- [x] Deploy updated code to Render
- [x] Run `node scripts/setup-db.js` in Render shell
- [x] Run `node scripts/migrate-portals.js` in Render shell
- [x] Verified portals loaded in Render logs
- [x] Removed all `PORTAL_*` env vars from Render

### Environment (Render)

- [x] `DATABASE_URL` set (from Render PostgreSQL)
- [x] `XMS_MODE=LIVE`
- [x] `XMS_API_BASE_URL_US` and `XMS_API_BASE_URL_UK` set
- [ ] `XMS_API_UPDATE_URL_US`, `_UK`, `_CA` — pending from XMS team
- [ ] `XMS_API_BASE_URL_CA` — pending from XMS team
- [x] `XMS_TOKEN_US` and `XMS_TOKEN_UK` set
- [ ] `XMS_TOKEN_CA` — pending CA token
- [x] `XMS_TIMEOUT_MS=8000`
- [x] `LOG_DIR=/app/logs`
- [x] `LOG_ACCESS_KEY=<secret>`
- [x] Render Disk mounted at `/app/logs` (1 GB)
- [x] Render upgraded to paid tier

### HubSpot

- [x] All 14 `xms_creation` dropdown options added
- [x] `xms_notes` property created — single-line text, internal name `xms_notes`
- [x] `xms_notes` added to company record view
- [x] Webhook subscription URL updated to production server
- [x] All portal Private Apps have `crm.schemas.companies.write` scope
- [x] All portal Private App tokens regenerated after scope update

### Code

- [x] 13-field validation before create, 11-field before update
- [x] Duplicate email guard — same portal (pre-XMS call)
- [x] Source-based guard — cross-portal (post-409)
- [x] Duplicate customer number on success write-back — correctly writes ALREADY_EXISTS
- [x] `xms_notes` on every HubSpot write-back
- [x] Country-based XMS URL — `XMS_API_BASE_URL_{COUNTRY}` with fallback
- [x] Country-based XMS token — `XMS_TOKEN_{COUNTRY}`
- [x] Atomic industry fan-out — all or nothing
- [x] Industry delete — global total for consistent hide/remove
- [x] Profile/Industry outcome log includes id + name
- [x] `isGatewayError` — 500-as-400 retried
- [x] `isWriteBackError` — write-back failures not misclassified
- [x] `subErrors[]` and `NOT_FOUND` XMS responses handled
- [x] CRM search API uses array not string for properties
- [x] `parseOriginalCompanyId()` — extracts HubSpot Record ID from XMS 409 source
- [x] Log file HTTP endpoint with try/catch on write
- [x] Portal registry loads from PostgreSQL — scales to 162+ franchises
- [x] Hot-reload endpoint — add/update portals without restart
- [x] `.env` fallback for local dev without DB
- [x] Null `originalCompanyId` in 409 — writes ALREADY_EXISTS instead of incorrect recovery
- [x] `GET /admin/portals` — list portal registry with country + active filters
- [x] CA country support — `XMS_API_BASE_URL_CA`, `XMS_TOKEN_CA`
- [x] Async file logger — `fs.appendFile` non-blocking, async `cleanupOldLogs`
- [x] Async log reader — `GET /logs` and `GET /logs/files` use `fs.promises`
- [x] Single PATCH card trigger — form fields + `xms_creation` merged into one call
- [x] Parallel industry pre-flight — `Promise.allSettled` for `getCurrentOptions` and `getOptionUsageCount`
- [x] HTTP keep-alive agents — per-hostname `https.Agent` in `xms.api.service.js` and `xms.update.api.service.js`
