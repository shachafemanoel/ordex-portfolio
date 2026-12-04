# OrdeX: Order Management System

![license](https://img.shields.io/badge/license-MIT-blue) ![Next.js](https://img.shields.io/badge/Next.js-16-black) ![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Prisma%207-4169E1) ![iOS](https://img.shields.io/badge/iOS-SwiftUI-F05138)

OrdeX is an independent SaaS project (in active development) for order management: intake, preparation, scheduling, payment and delivery. This repository holds the full source code: the Next.js web app, the API, the workflow engine, background workers, integrations and the companion iOS app. It also includes a Hebrew RTL demo you can open with fictional orders.

![OrdeX demo: order queue and order detail with the five-step workflow](docs/preview.png)

**Try it:** [open the guided Retzef demo](https://ordex-demo-ju11d2.v2.appdeploy.ai/) — a Hebrew walkthrough with a synchronized order-flow illustration, followed by free exploration. It uses fictional data and requires no account. Source and verification: [`demo-app/`](demo-app/).

The [original GitHub Pages demo](https://shachafemanoel.github.io/ordex-portfolio/demo/) and downloadable [`demo/index.html`](demo/index.html) remain available as a self-contained offline version.

> Project status and data policy
>
> - Independent SaaS project under active development
> - All examples, seeds and demos use fictional/synthetic data only
> - Not connected to real customer orders; no production usage is claimed

## The problem

In an installation business, an order can *look* ready to go while something is still missing: items not yet prepared, no delivery date, or an unpaid balance. Mistakes show up at the customer's door. The goal was a workflow that **won't let an order move forward until its prerequisites are met, and says exactly what's missing**.

![Blocked transition: "move to ready" is disabled until all items are prepared](docs/blocked-transition.png)

## The system

A full-stack Next.js system built as an independent SaaS project.

| | |
|---|---|
| **Scale** | 81 Prisma data models · 171 API routes · 171 test files · 1,750+ commits |
| **Core** | Order queue with calendar, kanban, map and list views · status automation through a rules engine · RBAC · Hebrew/English with RTL |
| **Integrations** | WooCommerce catalog sync and webhook order ingestion · WhatsApp and SMS (Twilio, Meta) · Google Calendar · Mapbox/Google Maps route planning |
| **Background work** | BullMQ workers on Redis for reminders, callbacks and sync jobs |
| **AI** | Gemini-based assistant for scheduling suggestions and data enrichment |
| **Ops** | PostgreSQL, Docker, staging/production environments, health checks and OpenTelemetry monitoring · a companion iOS app |

```mermaid
flowchart LR
    Woo[WooCommerce] -- webhooks / sync --> API
    UI["Next.js app<br/>queue · calendar · map"] --> API["API routes<br/>RBAC · validation"]
    API --> Rules["Workflow rules<br/>status machine + guards"]
    API --> DB[(PostgreSQL<br/>Prisma)]
    API --> Q[(Redis · BullMQ)]
    Q --> Workers["Workers<br/>reminders · callbacks · sync"]
    Workers --> Msg[WhatsApp / SMS]
    Workers --> Cal[Google Calendar]
    iOS[iOS app] --> API
```



## Engineering decisions

| Decision | Why |
|---|---|
| **The workflow is an explicit state machine** ([`lib/status-machine.ts`](lib/status-machine.ts)) | Every allowed transition is listed in one place, so "can this order go from X to Y?" has a single, testable answer. The API routes and the workflow and status-recalculation services all call it. |
| **Guards return reasons, not booleans** ([`lib/status-guards.ts`](lib/status-guards.ts), [`lib/workflow-requirements.ts`](lib/workflow-requirements.ts)) | A blocked button that doesn't say why creates support calls. Each guard returns the missing prerequisites, such as unprepared items, no delivery date or an outstanding balance, and the UI shows them. |
| **Departure requires full payment and a date** | The most expensive mistake is a truck leaving for an unpaid or unscheduled job. The rule lives in the domain layer, not in a form. |
| **Legacy statuses map forward** ([`domain/status/legacyStatusMap.ts`](domain/status/legacyStatusMap.ts)) | The status model was redesigned. Legacy statuses still display and resolve to their new equivalents, but nothing can create them anymore. |
| **Rules are plain functions** | The workflow rules depend only on the Prisma status enum, not on Next.js or the database client, so API routes, workers and tests all call the same code. |

## What's in this repo

```
app/            Next.js App Router: pages and 171 API routes
components/     React UI (queue, calendar, kanban, map, dashboards)
lib/            Domain services, workflow rules, integrations (WooCommerce, Twilio, Google)
domain/         Status model and legacy mapping
workers/        BullMQ background jobs
prisma/         Schema (81 models) and migrations
tests/          Vitest unit and integration tests, Playwright e2e
ios/            OrdexApp: SwiftUI companion app (XcodeGen project)
infra/          Local WooCommerce test store (WordPress Playground)
k8s/            Infrastructure manifests (examples only)
docs/release/   Release, deployment and tenant-isolation notes
demo/           Single-file portfolio demo with fictional orders
```


## Run it locally

Requires Node.js 22, PostgreSQL and Redis. Every integration key is optional for local development.

```bash
npm ci
cp .env.example .env          # fill in DATABASE_URL, REDIS_URL and AUTH_JWT_SECRET
npx prisma migrate deploy
npm run seed                  # fictional demo data
npm run dev                   # http://localhost:3000
```

```bash
npm test                      # Vitest
npm run typecheck
npm run test:smoke            # Playwright smoke test
```

`docker compose -f docker-compose.dev.yml up -d` starts PostgreSQL and Redis. [`docs/release/local-demo.md`](docs/release/local-demo.md) describes the full local pilot demo, including a WooCommerce test store.

**iOS:** `cd ios && xcodegen generate`, then open `OrdexApp.xcodeproj`.

**A walk through the single-file demo** ([`demo/index.html`](demo/index.html)):
1. Pick an order and move it to **בטיפול** (in progress).
2. Try **מוכן** (ready). It's blocked until the items are marked as prepared.
3. Try **בדרך** (out for delivery). It's blocked until a delivery date is set and payment is confirmed.
4. Complete the order and look at its action history.


## How I built it

I designed the domain model, the workflow rules and the integrations, and I own the codebase. For implementation I worked with AI coding agents (Claude Code, Google Jules, Cursor) as contributors: I wrote the specs and acceptance criteria and reviewed every change. About 1,300 of the 1,750+ commits are my own.

## Boundaries

All demo and seed data is fictional. No credentials are committed: configuration comes from environment variables (see `.env.example`), and a [gitleaks workflow](.github/workflows/gitleaks.yml) scans for leaked secrets.

**License:** [MIT](LICENSE). Security issues: see [SECURITY.md](SECURITY.md).

This repository is a curated snapshot of the codebase for portfolio/demo purposes. It is not connected to real customer data or live production systems. The development history (1,750+ commits) stays private.
