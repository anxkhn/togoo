# Togoo

[![Showcase & Launch Film](https://img.shields.io/badge/labs-labs.anaskhan.me%2Ftogoo-2F6844)](https://labs.anaskhan.me/togoo)
[![Live App](https://img.shields.io/badge/app-try%20live-1A1714)](https://togoo.anaskhaaan-28.workers.dev)
[![Cloudflare Workers](https://img.shields.io/badge/runtime-Cloudflare%20Workers-f38020?logo=cloudflare&logoColor=white)](https://workers.cloudflare.com/)
[![React 19](https://img.shields.io/badge/react-19-61dafb?logo=react&logoColor=1A1714)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/typescript-5.7-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

Token-based group scheduling for small plans. Set a date window, send one private link per guest, collect exact slot availability and lightweight preferences, review ranked best times, and confirm one final plan with venue details and yes/no RSVPs. Guests never create an account.

- **Showcase & launch film:** <https://labs.anaskhan.me/togoo>
- **Live app:** <https://togoo.anaskhaaan-28.workers.dev>

> [!TIP]
> Watch the 30-second product walkthrough and try the live app from the [Togoo showcase page](https://labs.anaskhan.me/togoo).

## Product Walkthrough

![Togoo landing page and interactive flow preview](docs/screenshots/landing.png)

### 1. Create a plan and generate private links

Choose a date range, meeting length, slot step, timezone, and optional preference questions (food, budget, preferred area, time of day, indoor/outdoor). Each invitee gets a random 32-character `/r/[token]` link with one-click copy, WhatsApp, email, and QR sharing.

![Create your plan flow](docs/screenshots/create-plan.png)

### 2. Guests tap exact slots with no sign-in

Invitees open their private link, see every slot pre-sized to the meeting duration in the event's timezone, tap the windows that work, and optionally answer the enabled preference prompts.

![Invitee availability slot picker](docs/screenshots/respond-slots.png)

### 3. Review ranked best times and overlap heatmap

The organizer dashboard scores every valid candidate window across four modes (`maximize_attendance`, `prioritize_required`, `vip_priority`, `time_optimized`), renders an availability overlap heatmap, and supports manual overrides (`block_time`, `force_include`, `force_exclude`) and CSV export.

![Organizer dashboard with ranked best times and overlap heatmap](docs/screenshots/organizer-dashboard.png)

### 4. Confirm the winner and track final RSVPs

Locking in a recommended slot requires venue name, address, and Google Maps link. Guests reopen their same private link to view the confirmed time, open Google Maps, add the plan to Google Calendar, and RSVP yes or no.

![Confirmed plan card with Google Maps and Add to Calendar](docs/screenshots/confirmed-plan.png)

> [!NOTE]
> Togoo is intentionally scoped to small-group coordination. It is not an account system, calendar sync service, automated email/SMS sender, or venue recommendation engine.

## How It Works

```mermaid
flowchart LR
    O[Organizer] -->|POST /api/p| API[Cloudflare Worker API]
    API --> D1[(Cloudflare D1)]
    O -->|Share /r/token| G[Guests]
    G -->|Pick exact slots| API
    API -->|Normalize slots & score| REC[Ranked Recommendations]
    REC -->|Confirm slot + venue| FINAL[Confirmed Plan + RSVPs]
```

### Scoring Modes

| Mode | What it prioritizes |
| --- | --- |
| `maximize_attendance` | Highest total headcount first |
| `prioritize_required` | Required attendee coverage weighted most heavily |
| `vip_priority` | Participant priority tiers weighted most heavily |
| `time_optimized` | Time-of-day and weekday/weekend preference fit |

## Quick Start

### Prerequisites

- Node.js 22+
- npm
- Wrangler CLI (for local and remote Cloudflare D1 migrations)

### Run locally

```bash
npm install
npm run db:migrate:local
npm run dev
```

Open `http://localhost:3000`.

### Seed anonymized demo data and run smoke tests

```bash
# Optional: seed a local 4-person "Friday Dinner" demo plan
npm run seed:local

# Run typecheck, unit tests, and production build
npm run check

# With the dev server running, verify the full HTTP scheduling loop
npm run smoke:local
```

> [!IMPORTANT]
> Schema changes must be added as new migration files under `drizzle/migrations/`. Never edit an already-applied migration.

<details>
<summary><strong>Application Routes & API Reference</strong></summary>

### Routes

| Route | Purpose |
| --- | --- |
| `/` | Landing page and browser-local recent plans |
| `/faq` | Product FAQ |
| `/events/new` | Multi-step organizer plan creator |
| `/r/[token]` | Private guest availability, preferences, and final RSVP view |
| `/e/[eventId]/organizer/[token]` | Organizer dashboard (people, best times, overrides, CSV export, finalize) |
| `/e/[eventId]/summary/[token]` | Token-gated live summary when enabled |
| `/e/[eventId]/final` | Public confirmed plan page |

### API Endpoints

Canonical handlers live under `/api/events`; the browser client calls matching `/api/p` aliases through `lib/client-api.ts`. Organizer routes require the `x-organizer-token` header.

| Method | Route | Purpose |
| --- | --- | --- |
| `POST` | `/api/events` | Create plan, organizer record, and organizer token |
| `GET` / `PUT` / `DELETE` | `/api/events/[eventId]` | Fetch, update, or delete plan (organizer) |
| `GET` / `POST` | `/api/events/[eventId]/participants` | List participants or add invitee with private token |
| `PUT` / `DELETE` | `/api/events/[eventId]/participants/[participantId]` | Update or remove invitee |
| `POST` | `/api/events/[eventId]/participants/[participantId]/token` | Rotate invitee token |
| `GET` | `/api/events/[eventId]/participants/export` | Export responses and final RSVPs as CSV |
| `POST` | `/api/events/[eventId]/respond` | Submit or update availability windows and preferences |
| `POST` | `/api/events/[eventId]/rsvp` | Submit final yes/no RSVP after confirmation |
| `GET` | `/api/events/[eventId]/recommendations` | Compute ranked candidates and store latest snapshot |
| `POST` | `/api/events/[eventId]/finalize` | Revalidate candidate and lock in confirmed details |
| `POST` | `/api/events/[eventId]/reopen` | Reopen a finalized plan |
| `GET` / `POST` / `DELETE` | `/api/events/[eventId]/overrides` | Manage `block_time`, `force_include`, and `force_exclude` rules |
| `GET` | `/api/validate-token` | Validate organizer or participant token |

</details>

<details>
<summary><strong>Data Model & Security</strong></summary>

```mermaid
erDiagram
    EVENTS ||--o{ PARTICIPANTS : has
    EVENTS ||--o{ INVITE_TOKENS : has
    PARTICIPANTS ||--o{ INVITE_TOKENS : owns
    EVENTS ||--o{ AVAILABILITY_WINDOWS : has
    PARTICIPANTS ||--o{ AVAILABILITY_WINDOWS : submits
    EVENTS ||--o{ PARTICIPANT_PREFERENCES : has
    EVENTS ||--o{ ORGANIZER_OVERRIDES : has
    EVENTS ||--o{ NORMALIZED_SLOTS : has
    EVENTS ||--o{ RECOMMENDATION_SNAPSHOTS : stores
    EVENTS ||--o| FINAL_SELECTIONS : confirms
    EVENTS ||--o{ ACTIVITY_LOG : logs
```

- **No accounts or sessions:** Access is controlled by 32-character alphanumeric tokens generated with `crypto.getRandomValues`.
- **Participant token rotation:** Regenerating an invitee's token immediately deactivates the previous token.
- **Server-side finalization check:** `POST /finalize` recomputes valid candidates on the server and rejects slots that are invalid or blocked by overrides.
- **Compact RSVP storage:** Final RSVPs are stored in D1 as integer codes (`0` pending, `1` yes, `2` no) and decoded at API, UI, and CSV boundaries.

</details>

<details>
<summary><strong>Scripts & Deployment</strong></summary>

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start local Vinext dev server |
| `npm run build` | Production build |
| `npm run typecheck` | Run TypeScript check |
| `npm test` | Run Vitest suite |
| `npm run check` | Typecheck, tests, and production build |
| `npm run smoke:local` | End-to-end local HTTP scheduling-loop smoke test |
| `npm run db:migrate:local` | Apply Cloudflare D1 migrations locally |
| `npm run db:migrate:remote` | Apply Cloudflare D1 migrations remotely |
| `npm run deploy:prod` | Run checks, apply remote migrations, and deploy to Cloudflare Workers |

For remote Drizzle tooling, keep local credentials in `.env` (never committed):

```env
CLOUDFLARE_ACCOUNT_ID=your_account_id
CLOUDFLARE_DATABASE_ID=your_database_id
CLOUDFLARE_D1_TOKEN=your_api_token
```

See [PRD.md](PRD.md), [TRD.md](TRD.md), [DESIGN.md](DESIGN.md), and [DEPLOY.md](DEPLOY.md) for deeper specs.

</details>
