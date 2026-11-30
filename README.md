# AATC Visitor Management System (VMS)

![VMC reception dashboard](docs/screenshots/vmc-10-dashboard.jpg)

**Enterprise visitor management for the Afreximbank African Trade Centre (AATC), Abuja.**
Hosts invite guests, security managers approve them, reception checks them in and issues passes, and gate staff verify QR codes. Every step is audited and works in English, French and Arabic (RTL).

> A typed full-stack **Turborepo** monorepo: a NestJS modular-monolith backend and a Next.js (App Router) frontend, sharing zod contracts and a Storybook-backed design system. Security-first (RBAC, audit logging, refresh-token rotation), event-driven (transactional outbox), observable (structured logs + correlation IDs), and deployed to AWS with Terraform.

All names and emails in the screenshots are seeded demo data.

---

## The problem

Visitors to a diplomatic/banking building used to be handled with paper logs, phone calls to hosts and manual badge printing. There was no reliable record of who was on site, which matters a lot during an evacuation. VMS replaces this with a single workflow from invitation to check-out, with role-specific dashboards and a full audit trail.

## Features

| Role | What they can do |
| --- | --- |
| **Host (staff)** | Invite single guests or groups (including CSV import), track request status, and get live updates when guests are approved or arrive |
| **Security manager** | Review pending requests, approve, deny or request more information, and flag visits |
| **Reception (VMC)** | See today's schedule, check visitors in and out, register walk-ins, assign visitor passes and access cards, and get an evacuation-assistance list |
| **Gate** | Scan the invitation QR code (or type the code) and see a valid / wrong-day / not-confirmed result |
| **Admin** | Manage users and roles, run analytics (visit volume, peak hours, average stay), and use a searchable audit trail with CSV export |
| **Visitor** | Gets a confirmation email with a QR code; can self-register at the desk via a walk-in QR code |

Also included: i18n in English, French and Arabic with full RTL, dark mode, and Okta SSO login.

## Architecture

```mermaid
flowchart LR
  subgraph Frontend [apps/frontend · Next.js 16]
    UI[Role dashboards<br/>next-intl · TanStack Query]
  end
  subgraph Shared [packages/]
    C[@vms/contracts<br/>zod schemas]
    DS[@vms/ui + @vms/tokens<br/>design system · Storybook]
  end
  subgraph Backend [apps/backend · NestJS 11 modular monolith]
    M[identity · visits · staff · alerts<br/>inbox · notes · notifications]
    O[(Transactional outbox)]
    A[Audit log]
  end
  DB[(PostgreSQL 16<br/>Prisma 6)]
  UI -- REST + JWT/refresh rotation --> M
  C -.-> UI & M
  DS -.-> UI
  M --> DB
  M --> O --> A
  M -. logs .-> Seq[(Seq)]
```

Infrastructure: Docker Compose locally, Terraform for AWS (RDS auto-migrate), GitHub Actions + Jenkins CI with SonarQube. See [docs/architecture.md](docs/architecture.md).

## Screenshots

| Host dashboard | Invite a guest |
| --- | --- |
| ![Host dashboard](docs/screenshots/staff-01-dashboard.jpg) | ![Invite form](docs/screenshots/staff-03-invite-form.jpg) |
| **Security manager review** | **Reception check-in and pass assignment** |
| ![SM review](docs/screenshots/sm-24-review.jpg) | ![Check-in](docs/screenshots/vmc-13b-checkin-pass.jpg) |
| **Gate QR verification** | **Admin analytics** |
| ![Gate](docs/screenshots/gate-25-valid.jpg) | ![Analytics](docs/screenshots/admin-insights-analytics.jpg) |
| **Audit trail** | **Arabic / RTL** |
| ![Audit trail](docs/screenshots/admin-27-audit.jpg) | ![Arabic RTL](docs/screenshots/lang-26-ar.jpg) |

<details><summary>Visitor confirmation email</summary>

<img src="docs/screenshots/visitor-09-email.jpg" width="420" alt="Confirmation email with QR code">
</details>

## Tech stack

Next.js 16 · NestJS 11 · Prisma 6 + PostgreSQL 16 · Tailwind v4 · Radix UI / React Aria · Storybook 9 · zod · TanStack Query · next-intl · Turborepo + npm workspaces · Docker · Terraform (AWS) · GitHub Actions / Jenkins · SonarQube · Jest.

## My role

I co-built VMS with [Gideon Ugorji (gidops)](https://github.com/gidops), who set up the repository and infrastructure. My work included:

- **Reception (VMC) dashboard**: the component setup and the dashboard refinements
- **Staff/host dashboard**: built out end to end
- **Audit logging** across the application, plus the Seq log server in Docker Compose
- An **architecture audit** of the codebase, with follow-up refactors across backend modules, shared contracts and the `@vms/ui` design system
- Admin signup flow

This is about 56% of added lines in the repo history. Its predecessor, a Laravel v1 that I mostly wrote, is [aatc_vms](https://github.com/prosper20/aatc_vms).

---

## Prerequisites

- **Node 20.x** (`nvm use` reads `20.11.0` from `.nvmrc`), npm ≥ 10
- **Docker Desktop** running (used for PostgreSQL)

## Installation

```bash
# 1. Clone
git clone https://github.com/prosper20/vms.git
cd vms

# 2. Install all workspaces (single root install)
nvm use
npm install

# 3. Build shared packages once (generates @vms/contracts dist, etc.)
npx turbo run build
```

`.env` files for local dev are already provided (`apps/backend/.env`,
`apps/frontend/.env`) and are gitignored.

## Run the project

DB in Docker, apps with hot reload:

```bash
# Start PostgreSQL (+ Adminer DB browser)
docker compose up -d postgres adminer seq

# Apply database migrations
cd apps/backend && npx prisma migrate deploy && cd ../..

# Backend  (terminal 1) → http://localhost:4000   (seeds an admin user on first boot)
npm run start:dev -w @vms/backend

# Frontend (terminal 2) → http://localhost:3000
npm run dev -w @vms/frontend
```

Open <http://localhost:3000> and sign in:

| Email | Password |
| --- | --- |
| `admin@aatc.org` | `Passw0rd!` |

> Prefer one command? `docker compose up --build` runs the whole stack in Docker —
> first set `DATABASE_URL`'s host to `postgres` in `apps/backend/.env`. See the
> [runbook](./docs/runbook.md).

### URLs

| Service | URL |
| --- | --- |
| Frontend (login) | <http://localhost:3000/> · `/fr`, `/ar` for French/Arabic (RTL) |
| Dashboard | <http://localhost:3000/dashboard> |
| Backend health | <http://localhost:4000/health> |
| Adminer | <http://localhost:8080> (System **PostgreSQL**, server **postgres**, user/pass/db **vms/vms/vms**) |
| Storybook | `npm run storybook -w @vms/ui` |

## Documentation

Detailed docs live in [`docs/`](./docs/README.md):

- [Architecture](./docs/architecture.md) — monorepo, modular monolith, events/outbox, auth/RBAC, observability, data model
- [Runbook](./docs/runbook.md) — running locally & in Docker, env vars, commands, migrations, deployment, troubleshooting
- [API](./docs/api.md) — endpoints, auth flow, request/response shapes
- [Design system](./docs/design-system.md) — tokens, components, Storybook, dark mode & RTL

(`CLAUDE.md` is the repo guide for AI assistants.)

## Repository layout

```
apps/
  frontend/        # Next.js app (login + dashboard, i18n, auth)
  backend/         # NestJS modular monolith (auth, events, audit, …)
packages/
  contracts/       # @vms/contracts — shared zod schemas/types
  ui/              # @vms/ui — design system + Storybook
  tokens/          # @vms/tokens — Tailwind v4 design tokens
  config/          # @vms/config — shared eslint/tsconfig presets
terraform/         # AWS infrastructure
docs/              # documentation
```

## Common commands

```bash
npx turbo run build              # build everything
npx turbo run lint:check typecheck test   # the CI gates
npx turbo run dev                # frontend dev server
npm run <script> -w @vms/backend # scope to one workspace
```

## Branches

`main` (production) · `staging` (pre‑prod) · `develop` (active development). CI
runs on push/PR to all three.


## Tests

```bash
npx turbo run lint:check typecheck test   # CI gates
npm run test -w @vms/backend              # Jest unit tests (with coverage)
npm run test:e2e -w @vms/backend          # e2e tests
```
