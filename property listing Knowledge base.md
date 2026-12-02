# Property Listing — Knowledge Base

Complete reference for the **Utah REIA Property & Notes Marketplace** project. This document covers the architecture, every serverless endpoint, data models, environment variables, scheduled jobs, the GoHighLevel front-end, deployment, security, and troubleshooting.

> **At a glance:** A serverless backend (Vercel) sits between a GoHighLevel (GHL) website and three Airtable bases (Properties, Notes, Subscribers). The backend hides all API tokens, uploads images to Cloudinary, sends transactional email via Gmail SMTP, and runs two daily cron jobs (digest + expiration cleanup).

---

## 1. What this project is

Utah REIA (a real-estate investors association) runs a members' marketplace with two listing types:

- **Properties** — houses, condos, land, etc. that members buy/sell.
- **Notes** — mortgage notes (debt instruments) that members trade, with note-specific fields (UPB, LTV, interest rate, note position, performance status…).

Members (sellers) list items from the website; buyers browse and send inquiries by email. Sellers can manage their own listings (change status, delete) after verifying ownership via an emailed code. Anyone can subscribe to alerts and receive an instant email when something new is listed, plus a daily digest.

The public site lives at **https://utahreia.org/property-listing-page** and is built inside GoHighLevel. All dynamic behavior is JavaScript embedded in GHL "Custom Code" elements that call the Vercel backend.

---

## 2. Architecture

```
┌──────────────────────────┐
│  GoHighLevel website      │   (HTML/CSS/JS pasted into Custom Code blocks)
│  utahreia.org/...         │
└────────────┬─────────────┘
             │  HTTPS (fetch)
             ▼
┌──────────────────────────┐
│  Vercel serverless (Node) │   property-listing-32ax.vercel.app/api/*
│  /serverless/*.js         │
└───┬───────────┬──────────┬┘
    │           │          │
    ▼           ▼          ▼
┌────────┐ ┌─────────┐ ┌────────────┐
│Airtable│ │Cloudinary│ │ Gmail SMTP │
│3 bases │ │ images   │ │ nodemailer │
└────────┘ └─────────┘ └────────────┘
```

- **Hosting / runtime:** Vercel serverless functions (`@vercel/node`), Node `>=18` (uses the global `fetch`).
- **Database:** Airtable REST API v0. **Three separate bases**, each with its own API key:
  - Properties base (`AIRTABLE_API_KEY` / `AIRTABLE_BASE_ID`) — table `Properties`.
  - Notes base (`AIRTABLE_NOTE_API_KEY` / `AIRTABLE_NOTE_BASE_ID`) — table `Notes`.
  - Subscribers base (`AIRTABLE_API_KEY_SUB` / `AIRTABLE_BASE_ID_SUB`) — table `Subscribers`.
- **Image storage:** Cloudinary (signed uploads).
- **Email:** Gmail SMTP via `nodemailer` (`smtp.gmail.com:587`, STARTTLS).
- **Spam protection:** Google reCAPTCHA v2 on the add-property flow.
- **Scheduling:** Vercel Cron (two jobs) + a redundant GitHub Actions workflow for expiration.

### Tech stack (package.json)

| Dependency | Version | Purpose |
|---|---|---|
| `airtable` | ^0.12.2 | Airtable SDK (used by `subscribers-router.js`) |
| `node-fetch` | ^3.3.2 | HTTP (most functions use the Node 18 global `fetch`) |
| `nodemailer` | ^7.0.11 | Sending email over Gmail SMTP |

Scripts: `npm run dev` → `vercel dev`; `npm run deploy` → `vercel --prod`.

---

## 3. Repository layout

```
Property-Listing/
├── serverless/                      # Vercel serverless functions (the backend)
│   ├── get-properties.js            # GET  list properties
│   ├── add-property.js              # POST create property (+reCAPTCHA, +notify)
│   ├── update-property-status.js    # POST change status (property OR note)
│   ├── delete-property.js           # POST delete (property OR note)
│   ├── upload-image.js              # POST image → Cloudinary
│   ├── contact-property.js          # POST inquiry email to property owner
│   ├── check-property-expiration.js # CRON  90-day expiry (properties + notes)
│   ├── get-notes.js                 # GET  list notes
│   ├── add-note.js                  # POST create note (+notify)
│   ├── contact-note.js              # POST inquiry email to note seller
│   ├── verification-router.js       # multi-route: email verification + contact-email lookup
│   └── subscribers-router.js        # multi-route: subscribe + notify + daily digest
├── GHL-Integration/                 # Front-end pasted into GoHighLevel
│   ├── home-page-updated.html       # The full marketplace page (~3,400 lines)
│   ├── add-property.html            # Standalone add-property form
│   ├── README.md                    # GHL embedding guide
│   └── SETUP-INSTRUCTIONS.md        # Page-by-page setup notes
├── docs/
│   ├── API_DOCUMENTATION.md         # ⚠️ Legacy Express-style API docs (see note below)
│   └── AIRTABLE_SETUP.md            # Airtable base/field setup guide
├── .github/workflows/
│   └── check-property-expiration.yml# Backup daily cron via GitHub Actions
├── Utah-REIA-Property-Listing-Documentation.html  # Non-technical overview (styled HTML)
├── AUTO_DELETE_SETUP.md             # Expiration-system setup guide
├── SECURITY-SETUP.md                # How/why tokens moved server-side
├── vercel.json                      # Routes + cron schedule
├── package.json
├── .env.local                       # Local secrets (gitignored)
└── .gitignore
```

> ⚠️ **`docs/API_DOCUMENTATION.md` is out of date.** It describes an older Express REST design (`GET /api/properties`, `PUT /api/properties/:id`, an `Inquiries` table, etc.) that does **not** match the current serverless implementation. Trust **this** knowledge base and the actual `serverless/*.js` files over that document. `docs/AIRTABLE_SETUP.md` is also partly legacy (older field names / single base).

---

## 4. Routing (vercel.json)

All requests are routed by path to a function. Several functions are "routers" that serve multiple logical endpoints and pick behavior from the URL (or an `?action=` query param).

| Public path | Function | Method(s) |
|---|---|---|
| `/api/get-properties` | get-properties.js | GET |
| `/api/add-property` | add-property.js | POST |
| `/api/update-property-status` | update-property-status.js | POST |
| `/api/delete-property` | delete-property.js | POST |
| `/api/upload-image` | upload-image.js | POST |
| `/api/contact-property` | contact-property.js | POST |
| `/api/check-property-expiration` | check-property-expiration.js | GET (cron, auth required) |
| `/api/send-verification-code` | verification-router.js | POST |
| `/api/verify-code` | verification-router.js | POST |
| `/api/get-property-contact-email` | verification-router.js | GET |
| `/api/get-note-contact-email` | verification-router.js | GET |
| `/api/verification(.*)` | verification-router.js | — |
| `/api/subscribe(.*)` | subscribers-router.js | POST |
| `/api/notify-subscribers` | subscribers-router.js | POST |
| `/api/notify-note` | subscribers-router.js | POST |
| `/api/daily-digest` | subscribers-router.js | GET/POST (cron, auth required) |
| `/api/subscribers(.*)` | subscribers-router.js | — |
| `/api/get-notes` | get-notes.js | GET |
| `/api/add-note` | add-note.js | POST |
| `/api/contact-note` | contact-note.js | POST |

**Base URL (production):** `https://property-listing-32ax.vercel.app`

### Cron schedule (vercel.json `crons`)

| Path | Schedule (UTC) | Job |
|---|---|---|
| `/api/subscribers?action=daily-digest` | `0 16 * * *` (16:00 UTC daily) | Send daily digest of last-24h listings |
| `/api/check-property-expiration` | `0 9 * * *` (09:00 UTC daily) | Warn/delete expiring listings |

> Note: `AUTO_DELETE_SETUP.md` and the GitHub Actions workflow mention `0 2 * * *` for expiration; the live `vercel.json` currently uses `0 9 * * *`. The GitHub Actions workflow (`.github/workflows/check-property-expiration.yml`) is a **redundant backup** that curls the same endpoint daily at 02:00 UTC with the `CRON_SECRET`. Vercel Cron requires a Pro plan.

---

## 5. Environment variables

Set these in **Vercel → Project → Settings → Environment Variables** (and mirror the ones you need locally in `.env.local`, which is gitignored).

### Airtable — Properties base
- `AIRTABLE_API_KEY` — personal access token for the Properties base.
- `AIRTABLE_BASE_ID` — e.g. `appvnc6bZuI2D2DSR`.
- `AIRTABLE_TABLE_NAME` — optional; defaults to `Properties` (only read by the expiration job).

### Airtable — Notes base
- `AIRTABLE_NOTE_API_KEY`
- `AIRTABLE_NOTE_BASE_ID`
- (table name is hard-coded as `Notes`)

### Airtable — Subscribers base
- `AIRTABLE_API_KEY_SUB`
- `AIRTABLE_BASE_ID_SUB`
- (table name is hard-coded as `Subscribers`)

### Cloudinary (image uploads)
- `CLOUDINARY_CLOUD_NAME`
- `CLOUDINARY_API_KEY`
- `CLOUDINARY_API_SECRET`

### Email (Gmail SMTP)
- `GMAIL_USER` — the sending Gmail address.
- `GMAIL_APP_PASSWORD` — a Gmail **App Password** (not the account password).
- `GMAIL_HOST` (optional, default `smtp.gmail.com`), `GMAIL_PORT` (optional, default `587`), `GMAIL_SECURE` (optional, default `false`) — only read by `subscribers-router.js`.

### Security / secrets
- `RECAPTCHA_SECRET` — Google reCAPTCHA v2 secret key (required by `add-property.js`).
- `VERIFICATION_SECRET` — HMAC signing key for verification tokens (falls back to an insecure default string if unset — **always set this in production**).
- `CRON_SECRET` — bearer token guarding the two cron endpoints; must match the GitHub Actions secret of the same name.

### Local `.env.local`
Currently contains only the Subscribers base credentials (`AIRTABLE_API_KEY_SUB`, `AIRTABLE_BASE_ID_SUB`). Everything else lives in Vercel.

---

## 6. Data models (Airtable)

### 6.1 `Properties` table

Fields the backend writes/reads (see `ALLOWED_FIELDS` in `add-property.js` — any field not in this whitelist is silently dropped before the Airtable call to avoid 422/500 errors):

| Field | Type | Notes |
|---|---|---|
| `Title` | Single line text | **Required** |
| `Price` | Number (currency) | **Required** |
| `Location` | Single line text | **Required** |
| `Category` | Single select / text | |
| `Property Type` | Single select | House, Apartment, Condo, Townhouse, Villa… |
| `Status` | Single select | `Available`, `Pending`, `Sold` (default Available) |
| `Description` | Long text | |
| `Contact's Name` | Single line text | Note the apostrophe in the field name |
| `Contact's Email` | Email | Used for inquiries, verification, expiration notices |
| `Contact's Phone Number` | Phone | |
| `Image` | Attachment | Array of `{ url }`; Cloudinary URLs |
| `Bedrooms` | Number | |
| `Bathrooms` | Number | |
| `Square Feet` | Number | |
| `Year Built` | Number | |
| `Amenities` | Long text | Comma-separated |
| `Contacted` | Checkbox | Set `true` when an inquiry is sent |
| `Expiration Warning Sent` | Checkbox | Set `true` after the 14-day warning email |

`createdTime` (Airtable system field) drives the 90-day expiration.

### 6.2 `Notes` table

Written by `add-note.js`. Field names (camelCase request body → Airtable field):

| Airtable field | Type | Required | Request key |
|---|---|---|---|
| `Title` | text | ✅ | `title` |
| `Asking Price` | number | ✅ | `askingPrice` |
| `Performance Status` | single select | ✅ | `performanceStatus` (Performing / Non-Performing / Sub-Performing) |
| `Contact's Email` | email | ✅ | `contactEmail` |
| `Status` | single select | default `Available` | `status` (Available / Under Contract / Sold) |
| `Contact's Name` | text | | `contactName` |
| `Contact's Phone Number` | phone | | `contactPhone` |
| `Date Listed` | date | auto-set to today | — |
| `Original Balance` | number | | `originalBalance` |
| `Current Balance` | number | | `currentBalance` (shown as UPB) |
| `Interest Rate` | number | | `interestRate` |
| `Monthly Payment` | number | | `monthlyPayment` |
| `LTV` | number | | `ltv` |
| `Term` | integer | | `term` |
| `Balloon` | integer | | `balloon` |
| `ITB` | number | | `itb` |
| `ITV` | number | | `itv` |
| `Note Position` | text/select | | `notePosition` (e.g. 1st, 2nd) |
| `Note Type` | text/select | | `noteType` |
| `Property Type` | text/select | | `propertyType` |
| `Property Address` | text | | `propertyAddress` |
| `State` | text | | `state` (uppercased) |
| `Description` | long text | | `description` |
| `Maturity Date` | date | | `maturityDate` |
| `Origination Date` | date | | `originationDate` |
| `Substitution of Collateral` | checkbox | | `substitutionOfCollateral` |
| `Images` | attachment | | `imageUrls` → `[{url}]` |

Note status values differ from properties: **`Available`, `Under Contract`, `Sold`**.

### 6.3 `Subscribers` table

| Field | Type | Notes |
|---|---|---|
| `Email` | Email | Unique; dedup checked on subscribe |
| `Name` | text | optional |
| `Phone` | phone | optional |
| `Subscribed` | checkbox | digest filters on `Subscribed = TRUE()` |

---

## 7. Endpoint reference

All functions set permissive CORS (`Access-Control-Allow-Origin: *`) except `subscribers-router.js`, which echoes a specific allow-list of origins (utahreia.org, GHL/LeadConnector/msgsndr domains, localhost) and falls back to `*`. All handle `OPTIONS` preflight.

### 7.1 `GET /api/get-properties`
Fetches up to **50** records with an explicit field list. Returns the raw Airtable response (`{ records: [...] }`). No filtering params are implemented server-side (filtering happens client-side in the GHL page).

### 7.2 `POST /api/add-property`
Body = property fields **plus** `recaptchaToken`.
1. Verifies `recaptchaToken` against Google siteverify using `RECAPTCHA_SECRET`.
2. Requires `Title`, `Price`, `Location`.
3. Strips `recaptchaToken`, filters to `ALLOWED_FIELDS`, creates the Airtable record.
4. Fire-and-forget POST to `/api/notify-subscribers` to send instant alerts (non-fatal).

Returns `{ success, message, data }`. On Airtable rejection it returns the Airtable error and the field names sent (helpful for debugging).

### 7.3 `POST /api/add-note`
Validates `title`, `askingPrice`, `contactEmail` (regex), `performanceStatus`. Maps camelCase body keys to Airtable field names (table above), sets `Date Listed` to today, then fire-and-forget POST to `/api/notify-note`. Returns `201 { success, id }`.

### 7.4 `GET /api/get-notes`
Fetches up to **100** Note records (all fields, to tolerate optional fields that may not exist yet). Returns raw Airtable response.

### 7.5 `POST /api/update-property-status`
Body: `{ recordId, status, type }`. `type` is `'property'` (default) or `'note'`, which selects the base/key/table.
- Property valid statuses: `Available`, `Pending`, `Sold`.
- Note valid statuses: `Available`, `Under Contract`, `Sold`.
PATCHes `Status` on the record. Returns `{ success, record }`.

### 7.6 `POST /api/delete-property`
Body: `{ recordId, type }`. Deletes from Properties or Notes depending on `type`. Returns `{ success, deleted }`. **Permanent.**

### 7.7 `POST /api/upload-image`
Body: `{ imageData }` (base64 data URI or remote URL). Signs a Cloudinary upload (SHA-1 of `timestamp` + secret) and uploads. Returns `{ success, url }` (the `secure_url`).
⚠️ Vercel has a **4 MB request-body limit** — large images 413. Compress client-side first.

### 7.8 `POST /api/contact-property`
Body: `senderName`, `senderEmail`, `message`, `recipientEmail` (required) + `senderPhone`, `propertyId`, `propertyTitle`, `propertyLocation`, `recipientName`. Sends **two** emails (branded HTML): one to the property owner (reply-to = sender) and a confirmation to the sender. If `propertyId` is given, marks the record `Contacted = true` (non-fatal). Succeeds if **either** email sends.

### 7.9 `POST /api/contact-note`
Same pattern as contact-property but for notes. Body: `noteId`, `noteTitle`, `recipientEmail`, `senderName`, `senderEmail`, `senderPhone`, `message`. Sends inquiry to the note seller + confirmation to the buyer. Uses the blue note-brand gradient.

### 7.10 Verification router (`verification-router.js`)
Stateless, token-based email verification so a seller can prove they own a listing before editing it. The code is **never stored server-side** — it is embedded in a signed, expiring token returned to the client.

- `POST /api/send-verification-code` — body `{ email, propertyId }`. Generates a 6-digit code, sets 10-minute expiry, builds an **HMAC-SHA256 token** (`base64(email|propertyId|code|expires|hash)`) using `VERIFICATION_SECRET`, emails the code, returns `{ token }`.
- `POST /api/verify-code` — body `{ email, propertyId, code, token }`. Recomputes the HMAC, checks signature, expiry, and that email/propertyId/code match. Returns `{ success }`.
- `GET /api/get-property-contact-email?propertyId=…` — returns `{ contactEmail }` from the Properties base.
- `GET /api/get-note-contact-email?noteId=…` — returns `{ contactEmail }` from the Notes base.

### 7.11 Subscribers router (`subscribers-router.js`)
- `POST /api/subscribe` — body `{ email, name?, phone? }`. Validates email, dedups against the Subscribers base, creates `{ Email, Subscribed: true, Name?, Phone? }`.
- `POST /api/notify-subscribers` — body `{ property }`. BCCs all subscribers a single-property "New Property Alert" email. (Called fire-and-forget by add-property.)
- `POST /api/notify-note` — body `{ note }`. BCCs all subscribers a "New Note Listed" email. (Called by add-note.)
- `GET|POST /api/daily-digest` — **cron.** Requires `Authorization: Bearer <CRON_SECRET>`. Collects properties + notes created in the last 24 h (`CREATED_TIME() >= yesterday`), builds a combined digest, and BCCs subscribers where `Subscribed = TRUE()`. No-ops if nothing new or no subscribers.

All subscriber emails share a branded wrapper (`emailWrapper`) with Utah REIA header/footer, an Unsubscribe link (`https://utahreia.org/unsubscribe`), and "View all listings" link. Properties use a purple gradient (`#667eea→#764ba2`); notes use a blue gradient (`#1e3a5f→#1e40af`).

### 7.12 `GET /api/check-property-expiration`
**Cron.** Requires `Authorization: Bearer <CRON_SECRET>`. Runs the same logic over **both** Properties and Notes bases in parallel:
- `EXPIRATION_DAYS = 90`, `WARNING_DAYS = 14`.
- For each record, computes age from `createdTime`.
- **If ≥ 90 days:** DELETE the record and email the contact a "listing expired" notice.
- **If within 14 days of expiry and `Expiration Warning Sent` is not set and a contact email exists:** email a warning and set `Expiration Warning Sent = true`.
Returns `{ success, properties: {checked,warned,deleted,errors}, notes: {...} }`.

---

## 8. Front-end (GoHighLevel)

The marketplace is embedded in GHL "Custom Code" blocks. The primary file is **`GHL-Integration/home-page-updated.html`** (~3,400 lines) which contains the entire single-page app: property grid + note grid, filters, add-property/add-note forms (with Cloudinary upload and reCAPTCHA), the contact modals, seller management (status/delete gated by email verification), and the subscribe form.

Front-end API config points at the production base URL. Endpoints the page calls:
`/api/get-properties`, `/api/update-property-status`, `/api/delete-property`, `/api/send-verification-code`, `/api/verify-code`, `/api/contact-property`, `/api/get-property-contact-email`, `/api/get-notes`, `/api/add-note`, `/api/contact-note`, `/api/get-note-contact-email`, `/api/upload-image`, `/api/subscribe`.

Embedding steps (see `GHL-Integration/README.md` and `SETUP-INSTRUCTIONS.md`): create a GHL page → add a Custom Code element → paste the file's contents → save & publish. The current secure version calls the Vercel backend, so **no Airtable tokens live in the front-end** anymore (older standalone widgets did — don't use those for production).

---

## 9. Key flows

**List a property**
GHL form → (optional) `/api/upload-image` for each photo → `/api/add-property` (with reCAPTCHA token) → Airtable create → fire-and-forget `/api/notify-subscribers` → subscribers get an instant email.

**Inquire about a listing**
Buyer fills contact modal → `/api/contact-property` (or `/api/contact-note`) → owner gets the inquiry (reply-to buyer), buyer gets a confirmation → property marked `Contacted`.

**Seller manages a listing**
Seller clicks manage → `/api/send-verification-code` emails a 6-digit code + returns a signed token → seller enters code → `/api/verify-code` validates → UI enables `/api/update-property-status` and `/api/delete-property`.

**Daily digest** (16:00 UTC cron) → one email summarizing last-24h properties + notes.

**Expiration** (09:00 UTC cron) → 14-day warning emails, then deletion at 90 days, for both properties and notes.

---

## 10. Deployment & operations

- **Deploy:** push to `main` → Vercel auto-deploys. Or `npm run deploy` (`vercel --prod`). Dev: `npm run dev` (`vercel dev`).
- **Project (per docs):** Vercel team `utahreia`, project `property-listing`, prod domain `property-listing-32ax.vercel.app`.
- **Cron requires Vercel Pro.** The GitHub Actions workflow is a backup for the expiration job (needs the `CRON_SECRET` repo secret) and can be triggered manually from the Actions tab (`workflow_dispatch`).
- **Manually trigger expiration:**
  ```bash
  curl -X GET https://property-listing-32ax.vercel.app/api/check-property-expiration \
    -H "Authorization: Bearer YOUR_CRON_SECRET"
  ```
- **Logs:** Vercel → project → Logs, filter by function name.

---

## 11. Security notes

- All Airtable/Cloudinary/Gmail secrets are server-side env vars — never shipped to the browser (this was the point of the `SECURITY-SETUP.md` migration).
- `add-property` is protected by reCAPTCHA v2.
- Seller edit/delete is gated by HMAC-signed, 10-minute verification tokens (`VERIFICATION_SECRET`). The code is not persisted anywhere; the token is self-validating.
- Cron endpoints require `CRON_SECRET` as a bearer token.
- **Action items / cautions:**
  - Set `VERIFICATION_SECRET` in prod (it has an insecure fallback default).
  - `SECURITY-SETUP.md` contains a **real-looking Airtable token and base ID** in plaintext — rotate that token and scrub the doc; never rely on values printed in committed markdown.
  - Consider tightening CORS from `*` to specific origins on the property/note functions (subscribers-router already does an allow-list).
  - No rate limiting is implemented.

---

## 12. Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| Add-property returns 400 "reCAPTCHA verification failed" | Missing/expired token, or `RECAPTCHA_SECRET` not set. |
| Add-property 500 "Missing Airtable credentials" | `AIRTABLE_API_KEY` / `AIRTABLE_BASE_ID` not set in Vercel. |
| A field silently doesn't save on a property | It's not in `ALLOWED_FIELDS`; add it there **and** in Airtable (exact, case-sensitive, mind the apostrophes). |
| Image upload fails with 413 | Image > 4 MB (Vercel body limit). Compress/resize client-side before upload. |
| Inquiry emails not arriving | Check `GMAIL_USER`/`GMAIL_APP_PASSWORD` (must be an App Password), spam folder, Vercel logs. Endpoint succeeds if either email sends. |
| Verification code "expired"/"invalid" | Codes last 10 min; ensure the same `VERIFICATION_SECRET` across deploys; email/propertyId/code/token must all match. |
| Cron not running | Vercel Pro required; confirm cron is Active; confirm `CRON_SECRET`. The GitHub Actions backup can cover expiration. |
| Expiration warning never updates | `Expiration Warning Sent` checkbox must exist (exact name) in both Properties and Notes tables. |
| Notes endpoints 500 | Confirm `AIRTABLE_NOTE_API_KEY` / `AIRTABLE_NOTE_BASE_ID` and that the `Notes` table/fields exist. |
| `docs/API_DOCUMENTATION.md` contradicts reality | It's legacy. Follow this knowledge base and the `serverless/*.js` source. |

---

## 13. Quick glossary

- **Note / Mortgage note** — a loan secured by real estate, traded as an asset. Fields like UPB (unpaid principal balance = `Current Balance`), LTV, ITV/ITB, note position (1st/2nd lien), performance status.
- **GHL** — GoHighLevel, the CRM/website platform hosting the public pages.
- **UPB** — Unpaid Principal Balance (displayed from `Current Balance`).
- **Digest** — the once-daily roundup email of new listings.
```
