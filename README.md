<p align="center">
  <img src="src/assets/logo.png" alt="Aahar Jeevan logo" width="84" />
</p>

<h1 align="center">Aahar Jeevan</h1>

<p align="center">
  A private nutritionist workspace for managing clients, building 7-day diet plans, tracking weekly body measurements, managing payments, and exporting branded printable PDF plans.
</p>

<p align="center">
  Built with <strong>React 19</strong>, <strong>TanStack Start</strong>, <strong>Tailwind CSS v4</strong>, and <strong>Supabase</strong>.
</p>

---

## Features

- **Dashboard (`/`)**
  - At-a-glance workspace metrics: total clients (with monthly additions), total plans created, and active (`On Track`) plans.
  - Instant client search by name or phone number, plus a recently viewed clients list stored in the browser (`localStorage`).
  - Quick **New Patient** modal with automatic BMI calculation, ideal body weight range (`±5 kg`), plan duration presets (`3`, `6`, `12` months, or custom), and options to start fresh, copy a plan from an existing client, or copy the default plan template.
- **Client Management (`/clients`)**
  - Search by name or phone, filter by payment status (`All`, `Done`, `Pending`, `Partial`), and sort by name or last plan date.
  - Visual plan status badges (`On Track` with remaining time, `Completed`, `Terminated`, `No Plan`) and INR payment badges.
  - Edit or delete clients, set or extend plan durations (`1–120` whole months, clamping month-end dates and restarting expired/terminated plans from today), and manually terminate active plans while retaining contracted dates.
- **3-Step Diet Planner (`/planner/$patientId`)**
  1. **Diet Plan (`?step=planner`)**: 7-day (`Mon`–`Sun`) meal editor with 8 default slots (`Early Morning`, `After 1 Hour`, `Workout`, `Breakfast`, `Lunch`, `Evening`, `Dinner`, `Bedtime`), editable meal times, custom slot add/rename/delete synced across all days, searchable/filterable food catalogue with inline CRUD, **Duplicate Day**, undo/redo (`Ctrl+Z` / `Ctrl+Y` or `Cmd+Shift+Z`), manual **Save as Draft**, 1.5-second debounced auto-save, serialized save queue, and unsaved-changes navigation guard.
  2. **Instructions (`?step=instructions`)**: Reusable instructions catalogue (`Tip`, `Avoid`, `General`) with search, category filter, highlight toggle (bold/red emphasis for print), inline CRUD, and per-plan **Tips** and **Avoid List** assignment backed by immutable snapshots.
  3. **Payment & Export (`?step=review`)**: Plan summary (days planned, total food items, draft/final status, day-by-day item counts), INR fee and payment tracking (`Done`, `Partial`, `Pending`), and branded print-to-PDF export via the browser print dialog.
- **Shared Food Catalogue (`/catalogue`)**
  - Create, edit, and delete shared food items (name and notes in the catalogue dialog; the underlying schema also supports category, serving, calories, protein, carbs, and fats for seeded entries, filtering, and plan snapshots).
  - Changes to or deletions of catalogue items do not alter previously saved diet plans.
- **Weekly Progress Tracker (`/progress/$patientId`)**
  - Newest-week-first cards tracking weight (`kg`) and chest, waist, lower waist, and thigh (`in`) measurements with editable recorded dates and week-over-week trend indicators.
  - Week 1 pre-fills the starting weight from the client's profile.
- **Branded Print / PDF Export**
  - Generates a print-ready Aahar Jeevan layout featuring client metrics (weight, ideal weight `±5 kg` range, BMI), the full 7-day meal schedule, and a dedicated **Tips & Avoid List** page.

---

## Screenshots

_Captured using synthetic sample data._

| Dashboard                                    | Login                                       |
| -------------------------------------------- | ------------------------------------------- |
| ![Dashboard](docs/screenshots/dashboard.jpg) | ![Login screen](docs/screenshots/login.jpg) |

| Client List                                  | Diet Planner — Step 1 (Meals)                       |
| -------------------------------------------- | --------------------------------------------------- |
| ![Client list](docs/screenshots/clients.jpg) | ![Diet planner meals](docs/screenshots/planner.jpg) |

| Diet Planner — Step 2 (Instructions)                            | Diet Planner — Step 3 (Payment & Export)                   |
| --------------------------------------------------------------- | ---------------------------------------------------------- |
| ![Diet planner instructions](docs/screenshots/instructions.jpg) | ![Payment and export review](docs/screenshots/payment.jpg) |

| Food Catalogue                                    | Weekly Progress Tracker                            |
| ------------------------------------------------- | -------------------------------------------------- |
| ![Food catalogue](docs/screenshots/catalogue.jpg) | ![Progress tracker](docs/screenshots/progress.jpg) |

---

## Tech Stack

| Layer                 | Technology                                                                                                                                                             |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Framework & SSR       | [TanStack Start](https://tanstack.com/start), [TanStack Router](https://tanstack.com/router), [React 19](https://react.dev/)                                           |
| State & Data Fetching | [TanStack Query](https://tanstack.com/query) with optimistic updates                                                                                                   |
| Language              | [TypeScript 5.8](https://www.typescriptlang.org/) (strict mode)                                                                                                        |
| Styling & UI          | [Tailwind CSS v4](https://tailwindcss.com/), [Radix UI](https://www.radix-ui.com/) / shadcn/ui, [Lucide](https://lucide.dev/), [Sonner](https://sonner.emilkowal.ski/) |
| Validation & Dates    | [Zod](https://zod.dev/), [date-fns](https://date-fns.org/)                                                                                                             |
| Database              | [Supabase](https://supabase.com/) (PostgreSQL via `@supabase/supabase-js` on the server only)                                                                          |
| Build & Deployment    | [Vite 7](https://vite.dev/), `@lovable.dev/vite-tanstack-config`, [Nitro](https://nitro.build/) (`vercel` preset)                                                      |
| Testing & Quality     | Node.js built-in test runner (`node --test`), ESLint, Prettier, SQL integrity checks                                                                                   |

---

## Routes

| Route                  | Description                                                                                                |
| ---------------------- | ---------------------------------------------------------------------------------------------------------- |
| `/`                    | Dashboard with workspace stats, search, recently viewed clients, and new patient creation                  |
| `/clients`             | Client directory with filtering, sorting, payment/plan status badges, edit/extend/terminate/delete actions |
| `/catalogue`           | Shared food catalogue management                                                                           |
| `/planner/$patientId`  | 3-step diet planner (`?step=planner \| instructions \| review`) and print/PDF export                       |
| `/progress/$patientId` | Weekly body-measurement tracker for a client                                                               |

---

## Project Structure

```text
.
├── .github/workflows/checks.yml     # CI checks (typecheck, test, lint, build on Node 24)
├── .env.example                     # Required server-only environment variable template
├── docs/screenshots/                # README desktop screenshots (synthetic sample data)
├── src/
│   ├── assets/logo.png              # Brand logo
│   ├── components/
│   │   ├── AppSidebar.tsx           # Persistent navigation sidebar & progress patient picker
│   │   ├── LoginScreen.tsx          # Password login screen
│   │   └── ui/                      # Radix / shadcn UI primitives
│   ├── hooks/                       # Shared React hooks
│   ├── lib/
│   │   ├── api/
│   │   │   ├── auth.functions.ts    # Server functions: verifyPassword, getAuthSession, logoutSession
│   │   │   └── database.functions.ts# Authenticated server functions for patients, foods, plans, progress, instructions, stats
│   │   ├── auth.server.ts           # Encrypted HttpOnly session cookie & constant-time password check
│   │   ├── dates.ts                 # Plan date calculation & extension helpers
│   │   ├── plan-save-queue.ts       # Serialized save queue & stale-response reconciliation
│   │   ├── store.tsx                # TanStack Query context & optimistic mutations
│   │   ├── supabase.server.ts       # Server-only Supabase service-role client
│   │   ├── types.ts                 # Domain types, default meal slots/times, plan status helpers
│   │   ├── useAuth.tsx              # Auth context, session refresh, logout cache cleanup
│   │   └── validation.ts            # Zod schemas shared by server functions and tests
│   ├── routes/
│   │   ├── __root.tsx               # App shell, AuthGate, QueryClientProvider, error/404 boundaries
│   │   ├── index.tsx                # Dashboard
│   │   ├── clients.tsx              # Client list
│   │   ├── catalogue.tsx            # Food catalogue
│   │   ├── planner.$patientId.tsx   # 3-step diet planner + print export
│   │   └── progress.$patientId.tsx  # Weekly progress tracker
│   ├── router.tsx                   # TanStack Router setup
│   ├── server.ts                    # SSR error wrapper entry
│   ├── start.ts                     # Request error middleware
│   └── styles.css                   # Tailwind v4 styles & print rules
├── supabase/
│   ├── migrations/
│   │   ├── 001_initial_schema.sql
│   │   ├── 002_add_plan_duration.sql
│   │   ├── 003_add_chest_to_progress.sql
│   │   ├── 004_instructions_table.sql
│   │   └── 005_security_and_integrity.sql
│   ├── seed.sql                     # Optional sample foods & patients
│   └── tests/integrity.sql          # Transactional PostgreSQL verification script (dev only)
├── tests/
│   ├── auth.test.ts                 # Session cookie, tampering, expiry, rotation tests
│   └── regressions.test.ts          # Date math, save queue, reconciliation, Zod validation tests
└── vite.config.ts                   # Nitro Vercel preset configuration
```

---

## Local Setup

### Prerequisites

- **Node.js 24** and **npm**
- A **Supabase** project (or local PostgreSQL database) with the migrations below applied

### 1. Install dependencies

```bash
npm ci
```

### 2. Configure environment variables

Copy `.env.example` to `.env` and fill in all four server-only variables:

```bash
cp .env.example .env
```

| Variable                    | Description                                                             |
| --------------------------- | ----------------------------------------------------------------------- |
| `SUPABASE_URL`              | Your Supabase project URL (`https://your-project.supabase.co`)          |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase service-role key (**server-only**)                             |
| `APP_PASSWORD`              | Long, unique shared workspace password                                  |
| `SESSION_SECRET`            | Random secret of at least 32 characters used to encrypt session cookies |

Generate a strong `SESSION_SECRET` once with:

```bash
node -e "console.log(require('node:crypto').randomBytes(48).toString('hex'))"
```

> **Important:** Keep `SUPABASE_SERVICE_ROLE_KEY`, `APP_PASSWORD`, and `SESSION_SECRET` strictly on the server. **Never** prefix them with `VITE_` or commit `.env` to version control.

### 3. Apply database migrations

Follow [Database Setup & Migrations](#database-setup--migrations) below before logging in or saving data.

### 4. Start the development server

```bash
npm run dev
```

---

## Database Setup & Migrations

Always **back up the database** before running migrations.

### Migrations overview

| File                             | Summary                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `001_initial_schema.sql`         | Creates `patients`, `foods`, and `plans` tables plus `idx_plans_patient`.                                                                                                                                                                                                                                                                                                                                                                                          |
| `002_add_plan_duration.sql`      | Adds `plan_start_date`, `plan_duration_months`, and `plan_end_date` to `patients`.                                                                                                                                                                                                                                                                                                                                                                                 |
| `003_add_chest_to_progress.sql`  | Creates `progress_entries` (if missing) and ensures the `chest` column exists.                                                                                                                                                                                                                                                                                                                                                                                     |
| `004_instructions_table.sql`     | Creates `instructions`, adds `plans.instructions` (`JSONB`), and seeds default Tips and Avoid List entries.                                                                                                                                                                                                                                                                                                                                                        |
| `005_security_and_integrity.sql` | Adds `gender`, `total_amount`, `amount_received`, and `is_terminated` to `patients`; repairs `progress_entries` and its index if omitted; enforces one plan per patient (`plans_one_per_patient`) and adds `revision`; enables RLS and revokes `anon`/`authenticated` access across all tables; adds `login_attempts` and `allow_login_attempt()` RPC; adds transactional `save_patient_plan()` RPC; backfills food and instruction snapshots into existing plans. |

### Fresh database

Apply the SQL files in numeric order:

1. `supabase/migrations/001_initial_schema.sql`
2. `supabase/migrations/002_add_plan_duration.sql`
3. `supabase/migrations/003_add_chest_to_progress.sql`
4. `supabase/migrations/004_instructions_table.sql`
5. `supabase/migrations/005_security_and_integrity.sql`
6. _(Optional)_ `supabase/seed.sql` for sample foods and patients

### Existing deployments

- The former duplicate `002_instructions_table.sql` has been renamed to `004_instructions_table.sql`. If your deployment already applied the instructions migration, **reconcile your migration history instead of re-running that `CREATE TABLE` script**.
- Verify that the `instructions` table and `plans.instructions` column already exist, then apply `005_security_and_integrity.sql`. Migration `005` also creates `progress_entries` automatically if it was previously omitted.
- Migration `005` runs inside a single transaction and **stops safely if multiple plans belong to the same patient**. It does not delete duplicate records—inspect them and manually retain/archive the desired version per patient before retrying.
- Existing plan snapshots are backfilled from the current `foods` and `instructions` catalogues. Content deleted prior to migration `005` cannot be recovered automatically.

---

## Security & Data Integrity

- **Server-side authentication & sessions**: Uses an encrypted `aahar_session` cookie (`HttpOnly`, `SameSite=Strict`, `Secure` in production, `sessionHeader: false`) with an **8-hour expiry**. Password comparison uses SHA-256 + `timingSafeEqual`. Changing `APP_PASSWORD` or `SESSION_SECRET` immediately invalidates existing sessions.
- **Fail-closed configuration**: Without `SESSION_SECRET` (≥ 32 chars), `APP_PASSWORD`, Supabase server credentials, and migration `005`, authentication and saves intentionally fail closed.
- **Logout cleanup**: Signing out clears the session cookie, cancels and clears cached TanStack Query patient data, and removes `aahar_recently_viewed` from `localStorage`.
- **Distributed login rate limiting**: Login attempts call the atomic `public.allow_login_attempt()` database RPC, capped at **30 attempts per minute globally** across all server instances. This intentionally avoids trusting client-supplied IP headers; during a burst, all users may need to wait up to one minute.
- **No direct browser database access**: Row-Level Security (RLS) is enabled with no browser policies, and all privileges on application tables and RPCs are revoked from `anon` and `authenticated`. Only authenticated server functions (`requireAuth()`) access Supabase using `service_role`.
- **Immutable catalogue snapshots**: When a food item or instruction is added to a plan, its content is snapshotted into the plan JSON so later catalogue edits or deletions never break historical diet plans.
- **Serialized saves & conflict protection**: Client edits are queued sequentially via `PlanSaveQueue`, and `save_patient_plan()` locks the patient row and verifies the expected `revision` (also updating `patients.last_plan_date` in `Asia/Kolkata` time). On a cross-tab revision conflict, copy unsaved work before reloading, then reapply it.
- **Scaling note**: This workspace uses a shared practice password. For a larger multi-practitioner team, replace shared-password auth with individual user accounts and role-based access control (RBAC).

---

## Scripts & Checks

| Command             | Purpose                                                                                  |
| ------------------- | ---------------------------------------------------------------------------------------- |
| `npm run dev`       | Start the Vite / TanStack Start dev server                                               |
| `npm run build`     | Build the production bundle (Nitro Vercel output)                                        |
| `npm run build:dev` | Build in development mode                                                                |
| `npm run preview`   | Preview the production build locally                                                     |
| `npm run typecheck` | Run TypeScript type checking (`tsc --noEmit`)                                            |
| `npm test`          | Run unit and regression tests (`node --experimental-strip-types --test tests/*.test.ts`) |
| `npm run lint`      | Run ESLint (with Prettier integration)                                                   |
| `npm run format`    | Format repository files with Prettier                                                    |

### CI & testing notes

- GitHub Actions ([`.github/workflows/checks.yml`](.github/workflows/checks.yml)) runs on Node 24 for every push and pull request: `npm ci`, `npm run typecheck`, `npm test`, `npm run lint`, and `npm run build`.
- Regression tests in `tests/` cover session security (tampering, headers, expiry, password rotation), plan date math, save queue ordering, stale acknowledgement reconciliation, and Zod validation. They **never connect to Supabase**.
- Format source changes with Prettier. Generated build outputs and `src/routeTree.gen.ts` are excluded from linting.

### Development PostgreSQL integrity test

After applying migration `005` to a **development** database, verify database-level guarantees with:

```bash
psql "$DATABASE_URL" -v ON_ERROR_STOP=1 -f supabase/tests/integrity.sql
```

This checks revision conflicts, duplicate-plan prevention, termination persistence, nullable field clearing, zero payment amounts, browser-role privilege revocation, and the 30/min login limit inside a transaction that **rolls back**. Do not run this against production.

---

## Deployment

Before deploying a new version:

1. Back up the database and apply `supabase/migrations/005_security_and_integrity.sql` (verifying any existing deployments as described above).
2. Configure `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `APP_PASSWORD`, and `SESSION_SECRET` in your hosting environment (server-only, no `VITE_` prefix).
3. Run `npm run typecheck`, `npm test`, `npm run lint`, and `npm run build`.
4. Deploy the generated Vercel output produced by Nitro (`preset: "vercel"` in `vite.config.ts`).

> Editing this repository does not run live database migrations or perform deployments automatically.
