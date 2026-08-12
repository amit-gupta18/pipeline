# Pipeline AI — HubSpot Integration — Architecture & Execution Plan

Note: this plan is written from the instructions PDF alone — I haven't seen the actual `airtable.py` / `notion.py` / `hubspot.py` stub files yet. Once you share those, tighten this against their actual function signatures rather than the generic pattern below (this is the common "CRM integrations" take-home shape used across several YC-adjacent companies, so the structure below should match closely, but confirm against the real stubs before writing code).

## 1. What you're actually building

A third OAuth-based integration (HubSpot) added to an existing app that already has Airtable and Notion wired up the same way. The task is almost entirely "mirror the existing pattern," not invent a new one — so step 1 is reading `airtable.py` and `notion.py` closely before writing any HubSpot code.

## 2. Backend shape (FastAPI + Redis)

Standard pattern for this kind of assessment (confirm against the real files):

```
/backend/integrations/
  airtable.py   -- reference implementation
  notion.py     -- reference implementation
  hubspot.py    -- to complete
  integration_item.py  -- shared IntegrationItem model (likely)
```

Redis's role is almost certainly **temporary state during the OAuth dance**:
- `authorize_hubspot`: generate a `state` token (CSRF protection), store it in Redis keyed by session/user with a short TTL, build the HubSpot authorization URL (client_id, redirect_uri, scope, state), return it to the frontend to redirect the user to.
- `oauth2callback_hubspot`: HubSpot redirects back with `code` + `state`. Verify `state` against what's in Redis (reject if missing/mismatched — this is the CSRF guard), exchange `code` for an access/refresh token via HubSpot's token endpoint, store the resulting credentials in Redis (again keyed by user/session, TTL matching token expiry or a session-length TTL), close the OAuth popup/window.
- `get_hubspot_credentials`: read the stored credentials back out of Redis for the current user/session, return them to the frontend (or use them server-side for the next call), and likely delete/rotate them from Redis after reading once (mirror whatever Airtable/Notion do here — some implementations are read-once, some persist for the session).

## 3. HubSpot OAuth specifics

- **Auth URL:** `https://app.hubspot.com/oauth/authorize?client_id=...&redirect_uri=...&scope=...`
- **Token exchange:** `POST https://api.hubapi.com/oauth/v1/token` with `grant_type=authorization_code`, `client_id`, `client_secret`, `redirect_uri`, `code`
- **Scopes needed:** at minimum whatever's required to read the objects you choose to surface in Part 2 (e.g. `crm.objects.contacts.read`, `crm.objects.companies.read`, `crm.objects.deals.read` — pick based on what you decide to load)
- Client ID/Secret: create your own free HubSpot developer test account + app, since the brief says the real ones are redacted for Airtable/Notion. Put them in a `.env`, never hardcode.

## 4. Part 2 — `get_items_hubspot`

Decide scope deliberately rather than trying to cover all of HubSpot's object model. Reasonable, defensible choice for an 1-2 hour assessment:

- **Contacts** (`GET /crm/v3/objects/contacts`) — universally understood object, easy to map to `IntegrationItem`
- Optionally **Companies** and/or **Deals** if time allows, to show you understand HubSpot has multiple object types, not just contacts

Map each HubSpot record to `IntegrationItem` (mirror whatever fields Airtable/Notion populate — typically something like `id`, `name`/`title`, `type`, `creation_time`, `last_modified_time`, `parent_path_or_name`, `url`). Not every field will have a HubSpot equivalent — leave those `None` rather than fabricating data, and that's fine per the brief ("some parameters may or may not be filled").

Use the access token from `get_hubspot_credentials` to call the HubSpot CRM API, paginate if needed (`after` cursor), convert each result, return the list. Print the list to console per the suggested output approach — don't over-invest in a UI table unless time allows and it's cheap given Airtable/Notion's existing display pattern.

## 5. Frontend shape (React)

- `hubspot.js` mirrors `airtable.js`/`notion.js`: likely a component with a "Connect HubSpot" button that opens the OAuth URL (from `authorize_hubspot`) in a popup, listens for the popup to close/redirect, then calls the backend to fetch credentials/status and flips the UI to "connected."
- Wire it into whatever parent component/switch statement lists available integrations (probably an `IntegrationForm.js` or similar) so HubSpot shows up as a selectable option in the UI, not just a standalone unused component.

## 6. Time allocation (assume ~2-3h total, tight before Friday deadline)

1. Read airtable.py/notion.py + hubspot.js pattern closely — 15 min
2. HubSpot developer app setup (client ID/secret, redirect URI, scopes) — 15 min
3. `authorize_hubspot` + `oauth2callback_hubspot` + `get_hubspot_credentials` — 45 min
4. `hubspot.js` + UI wiring — 30 min
5. `get_items_hubspot` (contacts, mapped to IntegrationItem) — 30 min
6. End-to-end test: connect → fetch items → console output — 15 min
7. Screen recording + brief write-up of approach — 15 min

## 7. What to double check once you have the actual code

- Exact `IntegrationItem` field names/types (don't guess — read the dataclass/model)
- Whether Airtable/Notion store credentials in Redis keyed by a fixed dev user_id/org_id, or a real session — match that pattern exactly for consistency
- Whether the OAuth flow uses a popup+postMessage pattern or a full redirect — mirror whichever the existing integrations use, don't introduce a new pattern
- Redis key naming convention already in use (e.g. `credentials:hubspot:{user_id}:{org_id}`) — follow it exactly rather than inventing your own