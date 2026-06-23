# GL Process v2.1

Automated HubSpot data sync between InXpress corporate and franchise portals for the UPS Green Light (GL) approval process.

The service runs every 60 seconds and processes each active franchise through three sequential phases: submitting GL requests to InXpress, handling resubmissions, and syncing UPS feedback back to the franchise.

---

## How It Works

```
index.js  (cron — every 60s)
  └── main.js  (iterates over active franchise list)
        └── For each franchise:
              Phase 1 → franchise-to-inxpress.js   (GL Request upsert)
              Phase 2 → franchise-resubmit.js       (GL Resubmit)
              Phase 3 → inxpress-to-franchise.js    (Feedback sync)
```

### Green Light Status Flow

```
[Franchise] "Request Green light"
       ↓  Phase 1
[InXpress]  "Green light Requested"   ←  UPS reviews externally
       ↓  (UPS enters decision)
[InXpress]  "Feedback Received from UPS"
       ↓  Phase 3
[Franchise] "Feedback Received from Corporate"
[InXpress]  "Feedback sent to Franchisee"

If resubmit needed:
[Franchise] "Resubmit Green light"
       ↓  Phase 2
[InXpress]  "Green light Requested"   (cycle repeats)
```

---

## Phases

### Phase 1 — Franchise → InXpress (GL Request)
**File:** `jobs/franchise-to-inxpress.js`

1. Queries the franchise HubSpot for companies with status `"Request Green light"`
2. For each company, checks whether an InXpress custom object already exists:
   - **Exists** — updates the existing custom object with the latest company data
   - **New** — batch-creates a new custom object in InXpress HubSpot
3. Writes the InXpress custom record ID back to the franchise company and sets status to `"Green light Requested"`

### Phase 2 — Franchise → InXpress (Resubmit)
**File:** `jobs/franchise-resubmit.js`

1. Queries the franchise HubSpot for companies with status `"Resubmit Green light"`
2. Updates or creates InXpress custom objects, flagging them with `resubmit_status: "true"`
3. Resets the franchise company status to `"Green light Requested"`

### Phase 3 — InXpress → Franchise (Feedback Sync)
**File:** `jobs/inxpress-to-franchise.js`

1. Queries InXpress HubSpot for custom objects with status `"Feedback Received from UPS"`
2. Pushes UPS decision data (approval/denial reasons, account numbers, revenue data) back to the franchise company record
3. Sets the franchise company status to `"Feedback Received from Corporate"`
4. Marks the InXpress custom object as `"Feedback sent to Franchisee"`

---

## Fields Synced (Franchise → InXpress)

| Franchise Field | InXpress Custom Object Field | Notes |
|---|---|---|
| `name` | `company_name` | |
| `contact_first_name` | `contact_first_name` | |
| `contact_last_name` | `contact_last_name` | |
| `start_date` | `start_date` | |
| `address` | `address` | Omitted if blank |
| `address2` | `address2` | Omitted if blank |
| `city` | `city` | |
| `zip` | `zip` | |
| `country` | `country` | |
| `state` | `state` | |
| `phone` | `phone` | |
| `annualrevenue` | `annualrevenue` | Omitted if blank |
| `ups_annual_revenue` | `ups_annual_revenue` | Strips `$` and `,` before syncing |
| `green_light_request_date` | `green_light_request_date` | |
| `franchise_number` | `franchise_number` | |
| `franchisee_portal_id` | `franchisee_portal_id` | |
| `hs_object_id` | `company_id` | Cross-portal link key |
| `hs_object_id` | `gl_process_customernum` | Duplicate link key |
| `does_this_company_have_multiple_locations` | `does_this_company_have_multiple_locations` | |
| *(system-set)* | `ups_green_light_process` | Set to `"Green light Requested"` |
| *(resubmit only)* | `resubmit_status` | Set to `"true"` in Phase 2 |

---

## Project Structure

```
gl-process-v2.1/
├── index.js                        # Cron scheduler (every 60s) — production entry point
├── main.js                         # Orchestrator — iterates franchise list, runs 3 phases
├── logger.js                       # Winston logger (console, timestamped)
├── jobs/
│   ├── franchise-to-inxpress.js    # Phase 1: GL Request upsert
│   ├── franchise-resubmit.js       # Phase 2: Resubmit handling
│   └── inxpress-to-franchise.js    # Phase 3: Feedback sync
├── utils/
│   ├── constants.js                # GL_STATUS enum values
│   ├── hubspot-config.js           # InXpress HubSpot headers and object type
│   ├── retry.js                    # Exponential backoff retry wrapper
│   └── startup-validator.js        # Validates env vars and HubSpot URLs on boot
├── scripts/
│   └── diagnose-feedback-skip.js   # Diagnostic tool for Phase 3 issues
├── .env                            # Local secrets (not committed)
└── .env.example                    # Template for required env vars
```

---

## Setup

### Prerequisites

- Node.js 22+
- HubSpot Private App tokens for InXpress corporate and each franchise portal

### Install

```bash
npm install
```

### Configure Environment

Copy `.env.example` to `.env` and fill in your values:

```env
# InXpress corporate HubSpot token
XPRESS_API_KEY=pat-na1-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# HubSpot custom object type ID for the GL process
XPRESS_CUSTOM_OBJECT_TYPE=2-38066883

# Logging level: debug | info | warn | error
LOG_LEVEL=info

# One entry per active franchise — key format: {REGION}{NUMBER}_{PORTAL_ID}
USA140_48136745=pat-na1-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
USA349_47909370=pat-na1-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### Manage the Franchise List

Edit the `franchiseList` array in `main.js`. Each entry must match a key in `.env`:

```js
const franchiseList = [
  "USA349_47909370",   // active
  // "USA150_47832810", // commented out = inactive
];
```

The format is `{REGION}{NUMBER}_{PORTAL_ID}` where `PORTAL_ID` is the HubSpot portal ID for that franchise.

---

## Running

| Command | Description |
|---|---|
| `npm start` | Run `main.js` once (single pass over all franchises) |
| `npm run prod` | Start the cron scheduler (`index.js`) — runs every 60 seconds |
| `npm run diagnose` | Run the Phase 3 diagnostic tool (see below) |
| `npm run lint` | Lint the codebase with ESLint |
| `npm run lint:fix` | Auto-fix lint issues |

---

## Diagnostics

If Phase 3 (feedback sync) is silently skipping companies, run:

```bash
# Check all active franchises
npm run diagnose

# Check a specific franchise
node scripts/diagnose-feedback-skip.js USA349_47909370

# Shorthand (number prefix only)
node scripts/diagnose-feedback-skip.js USA349 USA147
```

The script checks:
1. Which InXpress records have `"Feedback Received from UPS"` status for the franchise
2. Whether the linked company IDs actually exist in the franchise portal
3. Whether the HubSpot batch update succeeds, and logs full error detail if not
4. A plain-language diagnosis (missing `company_id`, 404s, API errors, no-ops)

---

## Reliability

- **Retry logic** — all HubSpot API calls use exponential backoff (default: 3 retries, starting at 500ms, factor 2x)
- **Batch fallback** — if a batch API call fails, each record is retried individually
- **Company existence check** — Phase 3 verifies each company ID exists in the franchise portal before attempting an update, preventing 404 batch failures
- **Startup validation** — on boot, validates that all HubSpot API URLs are correctly formed (no unresolved template variables)

---

## CI/CD

Bitbucket Pipelines (`bitbucket-pipelines.yml`) runs on every push:

- **Build and Test** — `npm install && npm start` on Node 22
- **Code Linting** — ESLint

---

## Dependencies

| Package | Purpose |
|---|---|
| `axios` | HubSpot API HTTP calls |
| `dotenv` | Environment variable loading |
| `node-cron` | Cron scheduling in `index.js` |
| `winston` | Structured logging |
