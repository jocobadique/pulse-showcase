<div align="center">

<img src="docs/pulse-logo.png" alt="Pulse logo" width="96" height="96" />

# Pulse

**A production-grade survey platform — build a form, publish it as a live event, and watch responses land on a real-time analytics dashboard.**

</div>

Build forms in a drag-and-drop builder, publish them as shareable live events (each with its own link and QR code), collect responses from anyone, and watch the results update in real time. No refresh, no waiting.

> **Note on this repository.** This is the public showcase for Pulse — documentation, architecture notes, and screenshots. The application source code is kept in a private repository. If you're a hiring manager or engineer who'd like a walkthrough or access, [reach out](#contact).

🔗 **Live app:** https://pulse-jocobadique.vercel.app/ · **Free to use right now.**

---

## Screenshots

![Pulse landing page](docs/screenshots/landing.png)

| Form builder                                                                                    | Live analytics                                                                                                       |
| ----------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| ![Drag-and-drop form builder with question palette and inspector](docs/screenshots/builder.png) | ![Real-time analytics: KPIs, response timeline, drop-off funnel, active-now counter](docs/screenshots/analytics.png) |
| **Workspace dashboard**                                                                         | **Event detail**                                                                                                     |
| ![Dashboard with KPI cards and recent activity](docs/screenshots/dashboard.png)                 | ![Event detail with public link, QR code, and lifecycle controls](docs/screenshots/event.png)                        |
| **Responses + CSV export**                                                                      |                                                                                                                      |
| ![Responses table with per-question columns and CSV export](docs/screenshots/responses.png)     |                                                                                                                      |

---

## What it does

- **Drag-and-drop form builder** — 9 question types (short/long text, multiple choice, dropdown, yes/no, rating, NPS, number, date) plus section breaks, with autosave every 2 seconds.
- **Conditional branching logic** — show or hide questions based on previous answers, evaluated client-side with zero round-trips.
- **Forms → events** — a _form_ is the reusable template; an _event_ is one live instance with its own slug, downloadable QR code, status (`draft → active → paused → closed`), and isolated response set. One form can power many events.
- **Public respondent view** — anyone with the link (`/r/<slug>`) can respond. No account needed. One-question-per-page or all-at-once.
- **Real-time analytics** — KPI cards, a drop-off funnel, and per-question breakdowns that update live as responses come in, powered by Postgres Realtime. Includes a live "active now" presence counter.
- **CSV export** — pull raw responses for any event.
- **Auth & workspaces** — email/password plus GitHub and Google OAuth; a workspace is auto-created on sign-up.
- **Dark mode** — system / light / dark via `next-themes`.

---

## Tech stack

| Layer              | Choice                                                      |
| ------------------ | ----------------------------------------------------------- |
| Framework          | **Next.js 16** (App Router, Server Components)              |
| Language           | **TypeScript** (strict mode)                                |
| UI                 | **React 19** + **Tailwind CSS** + **shadcn/ui**             |
| Data & auth        | **Supabase** — Postgres, Row-Level Security, Auth, Realtime |
| Server state       | **TanStack Query v5**                                       |
| Client state       | **Zustand** (form builder)                                  |
| Forms & validation | **React Hook Form** + **Zod**                               |
| Drag-and-drop      | **@dnd-kit**                                                |
| Charts             | **Recharts**                                                |
| Deploy             | **Vercel**                                                  |

Architected and built solo, **AI-assisted with [Claude Code](https://claude.com/claude-code)** to move fast without cutting corners on architecture or security.

---

## How it's built

A quick tour of the engineering decisions. For the full breakdown, see **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**.

- **Security model is Row-Level Security, not application code.** Every table has RLS policies; the public respondent view reads through the anonymous client and can only see _active_ events. The service-role key never touches the client bundle.
- **Public endpoints are abuse-hardened.** The anonymous submission route is rate-limited per IP and payload-bounded, CSV export neutralizes spreadsheet formula injection, and standard security headers (`X-Frame-Options`, HSTS, and more) ship by default.
- **Server Components by default.** Client components are opt-in (`"use client"`) only where interactivity, browser APIs, or live polling are genuinely needed.
- **Realtime is per-table Postgres publications.** Analytics dashboards subscribe to the `responses` table; channels are cleaned up on unmount to avoid leaks.
- **Conditional logic lives in one pure function** (`conditional-evaluator.ts`) shared by both the builder preview and the public form — single source of truth, no duplicated branching rules.
- **Server Actions return `{ data, error }`** — a discriminated union, never thrown exceptions, so the UI handles failures predictably. All inputs are Zod-validated.

---

## Architecture at a glance

```
Build  ─►  Publish  ─►  Respond  ─►  Analyze
 │           │            │            │
 form      event       /r/<slug>   live dashboard
(template) (live       (public,    (Realtime
            instance)   anon)       subscription)
```

See **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** for the data model, the form/event relationship, the RLS contract, and the realtime design.

---

## Contact

Built by **jocobadique**.

- 📧 badiquejoco@gmail.com
- 💼 https://www.linkedin.com/in/joco-badique-494b341b0/
- 🔒 Source code available on request.

---

<sub>Pulse · built with Next.js, React, TypeScript & Supabase · AI-assisted with Claude Code</sub>
