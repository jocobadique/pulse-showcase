# Architecture

A deeper look at how Pulse is built. This document is intended for engineers evaluating the project's depth.

## Mental model: forms vs. events

The single most important distinction in the system:

- A **form** is the *template* — the questions, their types, and the branching logic between them.
- An **event** is *one live instance* of a form — its own slug (`/r/<slug>`), QR code, status, schedule, and response set.

**One form → many events.** The same satisfaction survey can be published as separate events for different cohorts, weeks, or locations, and statistics never bleed across them. Responses are always scoped to the event, never aggregated across events of the same form unless explicitly requested.

This separation is load-bearing throughout the codebase: any query joining on `form_id` is suspect unless event scope was genuinely intended.

## The core flow

```
┌─────────┐     ┌──────────┐     ┌───────────┐     ┌──────────────┐
│  Build  │ ──► │ Publish  │ ──► │  Respond  │ ──► │   Analyze    │
└─────────┘     └──────────┘     └───────────┘     └──────────────┘
 builder         create event     public form        live dashboard
 (Zustand,       (slug + QR +      (/r/<slug>,        (Realtime sub,
  @dnd-kit,       status +          anon client,       KPIs, funnel,
  autosave 2s)    schedule)         pure branching)    per-question)
```

1. **Build.** The builder lives at `/forms/[formId]/edit` as a full-screen surface (no dashboard chrome). A Zustand store holds the working form state; `@dnd-kit` powers the question palette and canvas. The store is **in-memory only** — to survive accidental refreshes mid-edit, autosave debounces changes and persists them via a Server Action roughly every 2 seconds.

2. **Publish.** From the form detail view, the user creates an **event**: a slug, a status, and an optional schedule pointing at the form. Events carry a lifecycle — `draft → active → paused → closed` — and closing preserves history rather than deleting it. QR codes are generated client-side with `qrcode.react` and can be downloaded as an image.

3. **Respond.** Public visitors load `/r/<slug>` through the **anonymous** Supabase client — no auth. The form renders one-question-per-page or all-at-once. Question visibility is computed entirely client-side (see [Conditional logic](#conditional-logic)), so answering a branching question is instant.

4. **Submit.** Answers POST to `/api/responses`. The route handler validates the payload with Zod — bounded in size and answer count — rate-limits submissions per IP to resist spam, and inserts into the `responses` table. RLS permits the insert only for *active* events. The insert is broadcast by the Postgres realtime publication to every subscribed analytics dashboard.

5. **Analyze.** The owner opens `/(dashboard)/events/[eventId]/analytics`. KPI cards, a drop-off funnel, and per-question distributions are computed by `analytics-helpers.ts`. An "active now" counter subscribes to `responses` inserts and maintains a sliding-window presence count. Raw rows live at `/responses` with CSV export via `/api/export/[eventId]`.

## Routing

Next.js App Router, organized by trust boundary:

| Route group | Auth | Purpose |
| --- | --- | --- |
| `app/page.tsx` | public | Marketing landing page |
| `app/login`, `app/signup` | public | Auth entry; redirect to `/dashboard` |
| `app/(dashboard)/*` | **required** (proxy) | Protected app shell — dashboard, forms, events, settings |
| `app/forms/[formId]/{edit,preview}` | required | Full-screen builder + preview |
| `app/r/[slug]` | **public** | Respondent view — anon client, RLS-gated |
| `app/api/*` | mixed | Route handlers: `/responses` (POST), `/export/[eventId]` (CSV) |
| `app/auth/*` | — | OAuth + password-reset callback, sign-out |

Protection for the `(dashboard)` group is enforced in `proxy.ts` (Next.js 16's renamed edge middleware); public routes are deliberately excluded.

## Data model

Source of truth is the SQL under `supabase/migrations/` (the generated TypeScript types are a mirror). The schema evolved across these migrations:

| Migration | Concern |
| --- | --- |
| `001_initial_schema` | Core tables: workspaces, forms, events, responses |
| `002_rls_policies` | Row-Level Security policies for every table |
| `003_functions` | Postgres functions |
| `004_form_delete_orphans_event` | Cascade behavior when a form is deleted |
| `005_snapshot_event_schema` | Snapshot the form schema onto the event at publish time |
| `006_enable_realtime_responses` | Realtime publication for `responses` |
| `007_enable_realtime_forms_events` | Realtime publication for `forms` + `events` |
| `008_fix_responses_anon_insert` | Correct the anon insert policy for public submissions |
| `009_event_is_active_check_fn` | Helper to gate inserts on event status |
| `010_drop_anon_response_update` | Remove the unused public UPDATE policy on `responses` (tamper-prevention) |

A notable decision: migration **005 snapshots the form schema onto the event at publish time.** That means editing a form later doesn't retroactively change the structure of responses already collected against a live event — historical data stays coherent.

## Security: RLS is the contract

Authorization is enforced in the database, not scattered through application code.

- **Every table has RLS policies.** The app trusts them rather than re-implementing checks.
- **The public respondent path uses the anonymous client** and can only `select` *active* events and `insert` responses to them — a malicious visitor cannot read another workspace's data or write to a closed event.
- **The service-role key is server-only.** It never appears in a client bundle. Reaching for it on the client is treated as a design error.
- **`requireSession()`** (cached per request) derives auth state from the Supabase session cookie for Server Components.
- **The public submission endpoint is abuse-hardened.** It is rate-limited per IP and rejects oversized or over-long payloads, and anonymous clients can *insert* to active events but never *update* an existing response (an unused update policy was removed in migration 010).
- **CSV export neutralizes spreadsheet formula injection.** Respondent answers beginning with `= + - @` are escaped so an attacker-supplied cell can't execute when an owner opens the export.
- **Standard security headers ship globally** — `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, and HSTS.

## Realtime

- Realtime is opt-in **per table** via migrations 006/007 — `responses`, `forms`, and `events` each have an explicit publication. A new table needing realtime requires its own enable-publication migration.
- `useActiveSessions` subscribes to the `responses` table and maintains a sliding-window presence count for the "active now" indicator.
- **Channel cleanup is mandatory.** Subscriptions are torn down in the `useEffect` cleanup (`supabase.removeChannel(...)`); leaked channels otherwise accumulate across navigations.

## Conditional logic

`conditional-evaluator.ts` is the **single source of truth** for "is this question visible given the current answers." It is a **pure function** — same inputs, same output, no side effects, no database calls. Both the builder's live preview and the public respondent view call it, so branching behavior can't drift between what the author sees and what a respondent experiences.

## State management

| Kind | Mechanism | Notes |
| --- | --- | --- |
| Server state | `lib/queries/` in Server Components; TanStack Query on the client | Server Components are the default |
| Client state | Zustand (`lib/builder-store.ts`) | Builder only — kept deliberately narrow |
| Auth state | `requireSession()` from the session cookie | Cached per request |

The guiding principle: keep state as local as possible, and reach for global client state only where the builder genuinely needs it.

## Conventions worth calling out

- **Server Actions return `{ data, error }`** — a discriminated union, never thrown — and Zod-validate every input. The UI relies on this contract.
- **Server Components by default**; `"use client"` is opt-in.
- **shadcn/ui primitives are extended by composition**, not forked.
- **TypeScript strict**, generated DB types, no untyped `any` without justification.

## Stack summary

Next.js 16 · React 19 · TypeScript (strict) · Tailwind CSS · shadcn/ui · Supabase (Postgres + RLS + Auth + Realtime) · TanStack Query v5 · Zustand · React Hook Form + Zod · @dnd-kit · Recharts · next-themes · deployed on Vercel.
