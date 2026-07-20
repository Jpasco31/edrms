# Product Requirements Document (PRD)
## EDRMS v2 — Electronic Dental Record Management System

| | |
|---|---|
| **Product** | EDRMS v2 (Electronic Dental Record Management System) |
| **Client** | Clam‑Pasco Dental Clinic |
| **Document status** | Draft for developer hand‑off |
| **Version** | 2.0 |
| **Date** | 2026‑07‑20 |
| **Target stack** | Next.js (App Router, TypeScript) · Tailwind CSS · MySQL |
| **Replaces** | v1 — React (Vite) SPA + Express/Node REST API + MySQL |

---

## 1. Purpose of this document

This PRD describes a **ground‑up rebuild** of the existing EDRMS application. Version 1 is a
functional but early prototype (React + Vite frontend, Express/Node backend, MySQL database).
The goal of v2 is to deliver the **same clinical value with a modern, secure, maintainable
architecture** so the clinic can grow on it.

This document is written to be handed directly to a developer. It contains:

- What the product does today (v1 baseline) and its known problems.
- The target architecture and tech stack for v2.
- A complete feature specification (functional requirements).
- The data model / database schema.
- API / server‑action contracts.
- Non‑functional requirements (security, performance, accessibility).
- The **brand asset inventory** (assets are gathered in `docs/assets/brand/`).
- A phased delivery plan and acceptance criteria.

---

## 2. Product overview

EDRMS is an internal, **staff‑only** web application for a dental clinic. It lets clinic staff
manage patient records, schedule and track appointments, record clinical visits (treatments,
prescriptions, vital signs), and see an at‑a‑glance dashboard of the day's schedule.

### 2.1 Goals

1. **Fast, secure access** to complete patient information.
2. **Efficient appointment scheduling** with a calendar (month/week) and daily dashboard.
3. **Accurate clinical records** — visits, treatments rendered, prescriptions, vital signs,
   and running balance/billing per patient.
4. **Collaborative** — multiple staff can work in the system with role‑appropriate access.
5. A **maintainable, testable codebase** the clinic can extend.

### 2.2 Non‑goals (v2)

- Public/patient‑facing portal (no patient self‑booking).
- Direct integration with imaging hardware (digital radiography, intraoral cameras, CAD/CAM).
  These are aspirational and **out of scope** for v2, but the data model should not block them.
- Insurance claim submission / third‑party billing clearinghouses.
- Native mobile apps (the web app must be responsive instead).

### 2.3 Target users / roles

| Role | Description | Access |
|---|---|---|
| **Admin** | Clinic owner / lead dentist. | Full access + user management. |
| **Dentist / Staff** | Dentists and assistants using the system day‑to‑day. | Patients, appointments, visits, dashboard. Cannot manage user accounts. |
| **Receptionist** *(optional)* | Front‑desk scheduling only. | Appointments + patient contact info. No clinical/billing edit. |

> v1 was effectively "admin only" with a single flat account type. v2 introduces real
> role‑based access control (RBAC). If the clinic only wants Admin + Staff initially, ship those
> two and leave Receptionist behind a feature flag.

---

## 3. v1 baseline — what exists today

The current repository (`client/` + `server/`) implements the following. This is the functional
baseline v2 must **match or exceed**.

### 3.1 v1 tech stack

| Layer | v1 technology |
|---|---|
| Frontend | React 18 + Vite, React Router v6, Tailwind CSS 3 |
| Tables | TanStack Table (`@tanstack/react-table`) |
| Dates | Day.js |
| Icons | `react-icons` |
| Backend | Node.js + Express 4 |
| Auth | `express-session` (cookie session) + `bcrypt` |
| DB | MySQL via `mysql2` (raw SQL, callback style) |
| Hosting | Vercel (frontend); backend/DB local |

### 3.2 v1 implemented features

- **Authentication**: signup (with live username‑availability check and password‑strength
  rules), sign‑in, sign‑out, session lookup, edit account, get account by ID. Passwords hashed
  with bcrypt.
- **Dashboard**: "Today's Appointments" table (sortable, filterable, paginated) + stat cards for
  *Total Confirmed* and *Total Cancelled* appointments for the current day + a welcome panel.
- **Calendar**: month view and week view; add‑appointment modal; appointment‑detail card;
  edit appointment; confirm/cancel appointment.
- **Appointments**: create (auto‑links to an existing patient by matching the typed name),
  list, edit, get‑by‑id, count cancelled, count confirmed, patient‑exists check. Status is
  `Confirmed` / `Cancelled`.
- **Visits**: per‑patient visit table; view‑visit modal; add‑visit (with multiple treatments in
  a DB transaction); vital‑signs table + add‑vital‑signs. A **running balance** is computed as
  `SUM(treatment_fee) + additional_fees − amount_paid − discount`.
- **Treatments**: treatment catalog used as a dropdown in the add‑visit flow.

### 3.3 v1 known problems (the reasons for the rebuild)

These are **must‑fix** items. Each maps to a requirement later in this document.

**Security**
- The session secret is regenerated with `uuidv4()` on **every server start**, so all sessions
  are invalidated on restart. → *Use a stable secret from env.*
- The full user record **including the password hash** is written into the session. → *Never
  store secrets in the session/token.*
- **No auth middleware** protects the data routes — `/appointments`, `/visits/:id`,
  `/vital_signs/:id`, `/addVisit`, etc. are publicly reachable. → *All data access must require
  an authenticated session and role check.*
- CORS `methods` is misconfigured as a single string `"GET, POST, PUT"` instead of an array.
- Cookies are not `secure`/`httpOnly`/`sameSite` hardened; no HTTPS assumption; no rate limiting.

**Correctness / completeness**
- The visit table is **hardcoded to `patientID = 1`** (`fetch(".../visits/1")`) and vital signs
  to `visit_id = 2` — they are not wired to the actually selected patient/visit.
- Nav items **Add Record**, **Patient Records**, and **Manage** navigate to routes
  (`/addRecord`, `/patientRecordList`, `/manage`) that are **not implemented**. There is no real
  patient CRUD or user‑management screen.
- Appointments link to patients by **string‑concatenating the name** (`CONCAT(last_name, ', ',
  first_name, ' ', middle_name)`), which is fragile and breaks on duplicates/typos. → *Link by
  patient ID via a proper picker.*

**Engineering quality**
- Raw callback‑style SQL scattered in `server.js` (600+ lines, much of it commented‑out dead
  code); duplicated logic in `controllers/`, `routes/`, `validations/` that is entirely
  commented out.
- Hardcoded config: `localhost:3000`, DB credentials (`root` / empty password) checked into
  source. No `.env`.
- No input validation layer, no tests, no TypeScript, `alert()`‑based UX, no loading/empty/error
  states, fixed‑width layouts (`mx-96`) that aren't responsive.

---

## 4. v2 target architecture

### 4.1 Tech stack (required)

| Concern | Choice | Notes |
|---|---|---|
| **Framework** | **Next.js 15+ (App Router)** in **TypeScript** | Single codebase for UI + server. Replaces the separate React SPA and Express API. |
| **Styling** | **Tailwind CSS** | Reuse v1 brand tokens (see §9). |
| **UI components** | **shadcn/ui** (Radix + Tailwind) | Accessible primitives: dialog/modal, dropdown, table, form, toast. Replaces ad‑hoc modals + `alert()`. |
| **Database** | **MySQL 8** | **No Supabase.** Self‑managed or managed MySQL. |
| **ORM / DB access** | **Prisma** (recommended) or Drizzle | Type‑safe schema + migrations. Replaces raw `mysql2` callbacks. |
| **Auth** | **Auth.js (NextAuth v5)** — Credentials provider + database sessions | bcrypt/argon2 password hashing, JWT or DB session, middleware‑guarded routes. |
| **Validation** | **Zod** | Shared schema for client + server (route handlers / server actions). |
| **Forms** | **react‑hook‑form + Zod resolver** | Replaces uncontrolled inputs + manual validation. |
| **Data fetching** | **Server Components + Server Actions**; **TanStack Query** for client‑side mutations/caching where needed | |
| **Tables** | **TanStack Table** | Carry over; already used in v1. |
| **Dates** | **Day.js** or `date-fns` | |
| **Calendar** | `react-big-calendar` or a custom month/week grid (v1 built its own) | Must support month + week. |
| **Icons** | `lucide-react` | Replaces `react-icons`. |
| **Testing** | **Vitest** (unit) + **Playwright** (e2e) | |
| **Lint/format** | ESLint + Prettier | |
| **Hosting** | **Vercel** (app) + managed **MySQL** (see §4.3) | |

> **ORM recommendation:** Prisma for developer familiarity and first‑class MySQL migrations. If
> the team prefers edge/serverless‑friendly SQL, Drizzle is an acceptable substitute. Pick one
> and use it consistently.

### 4.2 Application structure (suggested)

```
edrms-v2/
├── app/
│   ├── (auth)/
│   │   ├── signin/page.tsx
│   │   └── signup/page.tsx          # gated: admin-created accounts (see §5.1)
│   ├── (app)/
│   │   ├── layout.tsx               # sidebar nav + auth guard
│   │   ├── dashboard/page.tsx
│   │   ├── calendar/page.tsx        # month/week views
│   │   ├── patients/
│   │   │   ├── page.tsx             # patient list  (fixes missing "Patient Records")
│   │   │   ├── new/page.tsx         # add patient   (fixes missing "Add Record")
│   │   │   └── [patientId]/page.tsx # patient detail + visits + vitals
│   │   ├── appointments/…
│   │   └── manage/page.tsx          # user management (fixes missing "Manage")
│   ├── api/                         # route handlers (if not using server actions)
│   └── layout.tsx
├── components/                      # shadcn/ui + app components
├── lib/
│   ├── auth.ts                      # Auth.js config
│   ├── db.ts                        # Prisma client
│   └── validators/                  # Zod schemas
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts
├── public/brand/                    # brand assets (from docs/assets/brand)
└── tests/
```

### 4.3 Deployment & environment

- **App**: Vercel (or any Node host). All secrets via environment variables — nothing hardcoded.
- **Database**: managed MySQL. Options (choose per budget): **Railway**, **AWS RDS for MySQL**,
  **Google Cloud SQL**, **Aiven**, or **PlanetScale** (MySQL‑compatible). *Not Supabase.*
- **Required env vars**:

  ```
  DATABASE_URL="mysql://user:pass@host:3306/edrms"
  AUTH_SECRET="<stable random 32+ byte secret>"   # fixes the regenerated-secret bug
  AUTH_URL="https://app.example.com"
  NODE_ENV="production"
  ```

---

## 5. Functional requirements

Each feature lists user stories and acceptance criteria. **FR‑x** = functional requirement.

### 5.1 Authentication & accounts (FR‑1)

- **FR‑1.1** Staff can **sign in** with username (or email) + password. Passwords verified with
  bcrypt/argon2. On success a secure session is established.
- **FR‑1.2** Sessions use **httpOnly, secure, sameSite=lax** cookies (or JWT) with a stable
  `AUTH_SECRET`. Sessions survive server restarts. Idle timeout configurable (default 60 min,
  matching v1's `maxAge`), with sliding renewal.
- **FR‑1.3** **Account creation is admin‑gated.** In v1 anyone could hit `/signup`. In v2, new
  staff accounts are created by an Admin from **Manage** (§5.6). A public self‑signup page may
  exist only for bootstrapping the first admin, then be disabled by env flag.
- **FR‑1.4** Password rules (carry over from v1, enforced with Zod on client + server): min 8
  chars, ≥1 uppercase, ≥1 digit, ≥1 special character. Live strength feedback + confirm‑password
  match indicator.
- **FR‑1.5** Username/email **uniqueness** validated live and enforced by a DB unique constraint.
- **FR‑1.6** **Sign out** clears the session/cookie.
- **FR‑1.7** A user can **edit their own profile** (first/middle/last name, birthdate). Password
  hashes and other users' secrets are **never** returned to the client.
- **FR‑1.8** **Every** page and data operation under `(app)/` requires an authenticated session;
  unauthenticated requests redirect to `/signin`. Enforced in `middleware.ts` **and**
  server‑side in each action (defense in depth).

### 5.2 Dashboard (FR‑2)

- **FR‑2.1** Show a **"Today's Appointments"** table: patient name, time, contact number, status,
  and a **View** action that opens the linked patient's record (only when a `patientId` exists).
- **FR‑2.2** Table supports **sorting, global filter/search, and pagination** (page sizes 5/10/20/30).
- **FR‑2.3** Stat cards for **today**: *Total Confirmed* and *Total Cancelled* appointments.
  (Consider adding *Total Scheduled Today* and *Upcoming* as enhancements.)
- **FR‑2.4** Personalized greeting using the signed‑in user's first name.

### 5.3 Patients (FR‑3) — *new/first‑class in v2*

> v1 referenced patients but never shipped patient CRUD screens. This is a priority gap to close.

- **FR‑3.1** **Patient list** page: searchable, sortable, paginated table of all patients
  (name, contact, last visit date, outstanding balance). Fixes the dead `Patient Records` nav.
- **FR‑3.2** **Add patient** form: last/first/middle name, birthdate, sex, contact number,
  address, email (optional), notes/medical alerts. Fixes the dead `Add Record` nav.
- **FR‑3.3** **Patient detail** page: demographics + tabs/sections for **Visits** and
  **Appointments**. Editable demographics.
- **FR‑3.4** Soft‑delete (archive) a patient (`is_deleted` flag) rather than hard delete, to
  preserve clinical history.

### 5.4 Appointments & calendar (FR‑4)

- **FR‑4.1** **Calendar** with **month** and **week** views (toggle). Appointments render on
  their scheduled date/time.
- **FR‑4.2** **Create appointment**: date, time, patient (via a **patient picker that links by
  `patient_id`**, not by name string — fixes the fragile CONCAT match), contact number, purpose.
  Allow booking for a not‑yet‑registered person (walk‑in) with a name + contact, flagged
  `is_previous_patient = false`.
- **FR‑4.3** Contact‑number validation (PH mobile format `09XXXXXXXXX`, carried from v1).
- **FR‑4.4** Click an appointment → **detail card** with edit and **confirm/cancel** actions.
- **FR‑4.5** **Edit appointment** (date, time, name, contact, purpose, status).
- **FR‑4.6** Status lifecycle: `Scheduled → Confirmed | Cancelled | Completed | No‑show`.
  (v1 only had Confirmed/Cancelled — extend but keep those two as the core.)
- **FR‑4.7** Prevent obvious double‑booking (same dentist/time) with a warning (soft block).

### 5.5 Visits, treatments, vital signs & billing (FR‑5)

- **FR‑5.1** **Visit list per patient** (fixes the hardcoded `patientId=1`): date, visit purpose,
  treatments rendered, and **running balance**. Sortable/paginated.
- **FR‑5.2** **Add visit**: visit purpose, date, one or more **treatments** (multi‑select from
  the treatment catalog), prescription, notes, additional fees, amount paid, discount. Inserting
  a visit + its treatments must be **atomic (transaction)** — carried over from v1's
  transaction, but with proper rollback + error surfacing.
- **FR‑5.3** **Balance** per visit computed server‑side:
  `SUM(treatment_fee for rendered treatments) + additional_fees − amount_paid − discount`.
- **FR‑5.4** **View visit** detail modal/page showing all visit fields.
- **FR‑5.5** **Vital signs** per visit (fixes hardcoded `visit_id=2`): temperature, pulse rate,
  systolic BP, diastolic BP, time taken. List + add. A visit may have multiple vital‑sign
  readings.
- **FR‑5.6** **Treatment catalog** management (Admin): list, add, edit, deactivate treatments
  (name + fee). v1 only read the catalog; v2 should let an admin maintain it.
- **FR‑5.7** Soft‑delete for visits and vital signs (`is_deleted`), matching v1's schema intent.

### 5.6 User management / "Manage" (FR‑6) — *new in v2*

- **FR‑6.1** Admin‑only page to **list staff accounts**.
- **FR‑6.2** Admin can **create** a staff account (assigns role) and **deactivate/reactivate** it.
- **FR‑6.3** Admin can **reset** a user's password (issues a temporary password or reset link).
- **FR‑6.4** Role assignment: `ADMIN` / `STAFF` (+ optional `RECEPTIONIST`).

### 5.7 Cross‑cutting UX (FR‑7)

- **FR‑7.1** Replace all `alert()` calls with **toast notifications** and inline form errors.
- **FR‑7.2** Every async view has **loading, empty, and error** states.
- **FR‑7.3** Fully **responsive** (mobile → desktop); no fixed viewport‑width hacks.
- **FR‑7.4** Consistent **sidebar navigation**: Dashboard, Patients, Calendar/Appointments,
  Treatments, Manage (admin only), plus user menu (profile, sign out).

---

## 6. Data model

Derived from the v1 SQL queries and extended for v2. Table/column names follow the v1 schema
where known so existing data can be migrated. Use Prisma models; snake_case columns via
`@map` if desired.

### 6.1 Entities

**`account`** (staff users)
| Column | Type | Notes |
|---|---|---|
| account_id | PK, auto‑inc | |
| username | varchar, **unique** | login |
| email | varchar, unique, nullable | recommended addition |
| password | varchar | bcrypt/argon2 hash — **never sent to client** |
| first_name / middle_name / last_name | varchar | |
| birthdate | date | |
| role | enum('ADMIN','STAFF','RECEPTIONIST') | replaces v1 `isAdmin` boolean |
| is_active | boolean, default true | for deactivation |
| created_at / updated_at | timestamp | |

**`patient`**
| Column | Type | Notes |
|---|---|---|
| patient_id | PK | |
| last_name / first_name / middle_name | varchar | |
| birthdate | date | |
| sex | enum, nullable | |
| contact_number | varchar | |
| email | varchar, nullable | |
| address | varchar, nullable | |
| medical_alerts | text, nullable | allergies etc. |
| is_deleted | boolean, default false | soft delete |
| created_at / updated_at | timestamp | |

**`appointment`**
| Column | Type | Notes |
|---|---|---|
| appointment_id | PK | |
| patient_id | FK → patient, nullable | null for walk‑ins/unregistered |
| name | varchar | display name (esp. for walk‑ins) |
| contact_number | varchar | |
| date_schedule | date | |
| time_schedule | time | |
| purpose | text | |
| is_previous_patient | boolean | |
| status | enum('SCHEDULED','CONFIRMED','CANCELLED','COMPLETED','NO_SHOW') | v1: Confirmed/Cancelled |
| created_at / updated_at | timestamp | |

**`visit`**
| Column | Type | Notes |
|---|---|---|
| visit_id | PK | |
| patient_id | FK → patient | |
| visit_purpose | varchar | |
| date_visit | date | |
| additional_fees | decimal(10,2) | |
| amount_paid | decimal(10,2) | |
| discount | decimal(10,2) | |
| prescription | text | |
| notes | text | |
| is_deleted | boolean, default false | |
| created_at / updated_at | timestamp | |

**`treatment`** (catalog)
| Column | Type | Notes |
|---|---|---|
| treatment_id | PK | |
| treatment_name | varchar | |
| treatment_fee | decimal(10,2) | |
| is_active | boolean, default true | new in v2 |

**`treatment_rendered`** (junction: visit ↔ treatment)
| Column | Type | Notes |
|---|---|---|
| id | PK | |
| visit_id | FK → visit | |
| treatment_id | FK → treatment | |
| *(optional)* fee_at_time | decimal(10,2) | snapshot fee so historical balances don't change if the catalog price changes |

**`vital_signs`**
| Column | Type | Notes |
|---|---|---|
| vital_sign_id | PK | |
| visit_id | FK → visit | |
| temperature | decimal(4,1) | |
| pulse_rate | int | |
| systolic_bp | int | |
| diastolic_bp | int | |
| time_taken | time | |
| is_deleted | boolean, default false | |

### 6.2 Relationships

- `account` — standalone (auth).
- `patient` 1‑to‑many `appointment`, `visit`.
- `visit` 1‑to‑many `treatment_rendered` and `vital_signs`.
- `treatment` 1‑to‑many `treatment_rendered`.

### 6.3 Migration note

Because v1 stores raw MySQL, provide a one‑time migration/seed script that: maps `isAdmin` →
`role`, backfills `status` enum values, and sets `fee_at_time` from current treatment fees for
existing `treatment_rendered` rows.

---

## 7. Server / API contract

v2 should prefer **Next.js Server Actions** for mutations and **Server Components** for reads.
If REST route handlers are used instead, mirror the v1 endpoints below (all now **auth‑guarded**
and validated with Zod). Table maps the v1 endpoint → v2 responsibility.

| v1 endpoint | Method | v2 equivalent | Auth |
|---|---|---|---|
| `/signin` | POST | Auth.js credentials sign‑in | public |
| `/signup` | POST | admin create‑user action (public bootstrap only) | admin |
| `/signout` | GET | Auth.js sign‑out | session |
| `/session` | GET | Auth.js `auth()` / session helper | session |
| `/accounts` (username check) | POST | `checkUsernameAvailable(username)` | public (rate‑limited) |
| `/account/:id` (edit) | PUT | `updateProfile` action | owner/admin |
| `/getAccountById` | POST | server read | session |
| `/appointments` (list) | GET | `listAppointments` | session |
| `/appointments/add` | POST | `createAppointment` | session |
| `/appointments/edit/:id` | PUT | `updateAppointment` | session |
| `/appointments/:id` | GET | `getAppointment` | session |
| `/appointments/totalCancelled` | POST | `countAppointments({status,date})` | session |
| `/appointments/totalConfirmed` | POST | `countAppointments({status,date})` | session |
| `/appointments/patient` (exists) | POST | patient picker query | session |
| `/visits/:patientId` | GET | `listVisits(patientId)` — **param, not hardcoded** | session |
| `/addVisit` | POST | `createVisit` (transactional) | session |
| `/vital_signs/:visitId` | GET | `listVitalSigns(visitId)` — **param, not hardcoded** | session |
| `/addVitalSigns` | POST | `addVitalSigns` | session |
| `/treatmentDropdownOptions` | GET | `listTreatments` | session |

**Contract rules**
- All inputs validated with Zod; reject with 400 + field errors.
- All queries parameterized (Prisma handles this) — no string‑built SQL.
- Money math done server‑side with decimals.
- Errors return structured JSON `{ error, fields? }`; never leak stack traces in production.

---

## 8. Non‑functional requirements

### 8.1 Security (highest priority — this is why we rebuild)

- **NFR‑S1** Stable `AUTH_SECRET` from env; sessions survive restarts.
- **NFR‑S2** Never store password hashes or other secrets in the session/JWT or send them to the
  client.
- **NFR‑S3** All `(app)` routes and every server action **enforce authentication + role** server‑side.
- **NFR‑S4** Cookies `httpOnly` + `secure` + `sameSite`; HTTPS everywhere.
- **NFR‑S5** Rate‑limit auth and username‑check endpoints.
- **NFR‑S6** No secrets or DB credentials in source; all via env. Rotate any credentials that
  ever lived in the v1 repo.
- **NFR‑S7** Passwords hashed with bcrypt (cost ≥ 10) or argon2id.
- **NFR‑S8** RBAC checks on admin‑only features (Manage, treatment catalog edit).
- **NFR‑S9** Basic audit fields (`created_at`/`updated_at`) on all tables; consider an audit log
  for clinical edits. (Patient health data is sensitive — treat accordingly.)

### 8.2 Performance
- Server‑render list pages; paginate server‑side for large tables. First contentful paint < 2s on
  clinic broadband. Index FKs and common filter columns (`date_schedule`, `patient_id`, `status`).

### 8.3 Accessibility
- WCAG 2.1 AA: keyboard‑navigable modals/menus (shadcn/Radix provides this), labelled form
  fields, sufficient contrast (verify the brand cyan `#189AB4` on white for text).

### 8.4 Reliability & quality
- Vitest unit coverage for balance calculation, validators, and RBAC. Playwright e2e for the core
  flows (sign‑in → create patient → book appointment → add visit → view balance).
- CI: typecheck + lint + tests on every PR.

### 8.5 Browser support
- Latest Chrome, Edge, Firefox, Safari. Responsive down to ~375px width.

---

## 9. Design system & brand

### 9.1 Colors (carried from v1 `tailwind.config.js`)

| Token | Hex | Use |
|---|---|---|
| `custom-blue` | `#189AB4` | Primary (headers, primary buttons, accents) |
| `custom-green` | `#6ED178` | Success / primary CTA (Add, Log in) |
| `custom-gray` | `#F0F0F0` | Panel / card backgrounds |

> Verify `#189AB4` text on white meets AA contrast; darken for small text if needed.

### 9.2 Typography
- **Montserrat** (headings) and **Karla** (body) — from v1. Load via `next/font`.

### 9.3 Brand assets — **gathered in `docs/assets/brand/`**

The following assets were extracted from the v1 client (`client/src/assets/`) and collected into
this repo under **`docs/assets/brand/`** for the developer. Re‑export crisp/SVG versions where
noted; place production copies under `public/brand/` in v2.

| File | Dimensions | Size | Purpose | v2 action |
|---|---|---|---|---|
| `dentalClinicLogo.png` | 429×400 | 35.5 KB | Primary clinic logo (signup/login hero) | Keep; request SVG/2× for crispness |
| `clinicLogo.png` | 99×78 | 4.5 KB | Small logo / navbar mark | Keep; use as sidebar logo |
| `cardbg.png` | 900×600 (JPEG) | 52.1 KB | Dashboard card background image | Optional; re‑optimize as WebP |
| `add-icon.png` | 24×24 | 390 B | "Add" action icon | **Replace** with `lucide-react` `Plus` |
| `calendar-icon.png` | 24×24 | 230 B | Calendar nav icon | **Replace** with lucide `Calendar` |
| `folder-icon.png` | 24×24 | 402 B | Records nav icon | **Replace** with lucide `Folder` |
| `eye-icon.png` | 48×48 | 720 B | Show/hide password toggle | **Replace** with lucide `Eye`/`EyeOff` |
| `icon-check.png` | 48×48 | 841 B | Password‑match / success indicator | **Replace** with lucide `Check` |
| `logout-icon.png` | 32×32 | 376 B | Sign‑out icon | **Replace** with lucide `LogOut` |

> **Recommendation:** keep only the **logos** (and optionally `cardbg`) as image assets; swap all
> small UI icons for `lucide-react` for consistency, theming, and crispness at any size. The PNG
> icons are retained in `docs/assets/brand/` as a visual reference for what the UI used.

Assets intentionally **dropped**: `react.svg`, `vite.svg` (framework defaults, not brand).

---

## 10. Delivery plan (phased)

| Phase | Scope | Exit criteria |
|---|---|---|
| **0 — Foundation** | Next.js + TS + Tailwind + shadcn scaffold; Prisma schema + migrations; Auth.js sign‑in/out; `middleware.ts` guard; env config; seed script; CI. | A user can sign in; protected routes redirect when logged out; DB migrates cleanly. |
| **1 — Patients & Auth polish** | Patient list / add / detail; profile edit; admin‑gated account creation; password rules. | Full patient CRUD; RBAC enforced; no password ever leaves server. |
| **2 — Appointments & Calendar** | Month/week calendar; create/edit/confirm/cancel; patient picker (by ID); double‑book warning. | Book, edit, cancel from calendar; appointments link to real patients. |
| **3 — Visits, Treatments, Vitals, Billing** | Visit list/add (transactional) tied to selected patient; vital signs tied to selected visit; treatment catalog admin; balance calc. | Balances correct; no hardcoded IDs; treatments manageable. |
| **4 — Dashboard & Manage** | Today's appointments + stat cards; user management page. | Dashboard matches v1 + fixes; admins manage staff. |
| **5 — Hardening** | Accessibility pass, responsive pass, e2e tests, error/empty/loading states, perf/indexes, docs. | e2e green in CI; AA checks pass; README + runbook. |

---

## 11. Acceptance criteria (definition of done)

The v2 build is accepted when:

1. All **FR‑1 … FR‑7** are implemented and demoed.
2. Every v1 **known problem in §3.3 is resolved** (no hardcoded patient/visit IDs; auth guards on
   all data ops; stable session secret; no password in session; missing pages built; patient
   linkage by ID).
3. Security NFRs (§8.1) verified — including an auth check that a logged‑out user cannot reach any
   data endpoint/action.
4. Balance calculation matches the v1 formula and is covered by unit tests.
5. The app is responsive and uses toasts/inline errors (no `alert()`).
6. CI (typecheck + lint + unit + e2e) passes.
7. No secrets in source; all config via env.

---

## 12. Open questions for the client

1. **Roles**: ship Admin + Staff only, or also Receptionist in v2?
2. **Billing depth**: is the per‑visit running balance enough, or do you need statements/receipts
   and payment history over time?
3. **Multiple dentists**: should appointments/visits be assigned to a specific dentist (needed for
   double‑booking rules and per‑dentist schedules)?
4. **Data migration**: is there existing v1 production data to migrate, or is this a fresh start?
5. **Imaging/diagnostics integrations** — confirmed out of scope for v2? (Data model leaves room.)
6. **Hosting/DB budget** — which managed MySQL provider (affects setup, not the code)?

---

## Appendix A — v1 → v2 file/feature mapping (quick reference)

| v1 artifact | v2 replacement |
|---|---|
| `server/server.js` (Express, raw SQL) | Next.js server actions / route handlers + Prisma |
| `server/db/db_connection.js` (hardcoded creds) | `lib/db.ts` (Prisma, env `DATABASE_URL`) |
| `server/configs/sessionConfigs.js` (uuid secret) | Auth.js config with stable `AUTH_SECRET` |
| `client/` React‑Vite SPA | Next.js App Router UI |
| `pages/Login.jsx`, `Signup.jsx` | `app/(auth)/signin`, `signup` |
| `pages/dashboard.jsx` | `app/(app)/dashboard` |
| `pages/calendarpage.jsx` + calendar components | `app/(app)/calendar` |
| `components/VisitTable.jsx` (patient=1 hardcoded) | `app/(app)/patients/[patientId]` visits |
| `components/ViewModal.jsx` (visit=2 hardcoded) | visit detail + vitals by real id |
| Dead nav routes (`/addRecord`, `/patientRecordList`, `/manage`) | `patients/new`, `patients`, `manage` (built) |
| `react-icons` PNG icons | `lucide-react` |
</content>
