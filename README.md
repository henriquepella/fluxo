<div align="center">

# Fluxo

**Personal finance app for tracking income, expenses and monthly budgets.**

I defined the scope, reviewed the code for each module and checked the main workflows in the browser and with automated tests.

[Project overview](https://www.henriquepella.com.br/en/projects/fluxo) · [Projeto em português](https://www.henriquepella.com.br/pt/projects/fluxo)

[![CI](https://github.com/henriquepella/fluxo/actions/workflows/ci.yml/badge.svg)](../../actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)](#)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-FE5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org)

Track accounts, transactions and category budgets, review cash flow by month,
and export transactions as CSV.

</div>

---

> **Status: completed personal project (2026).** The version showcased in the
> portfolio includes the cash-flow dashboard, accounts, transactions, category
> budgets and CSV export. See the [case study and screenshots](https://portifolio-henrique-aguiar-de-souza-pellas-projects.vercel.app/pt/projects/fluxo).

[![Fluxo dashboard showing monthly income, expenses, balance and a six-month chart](https://portifolio-henrique-aguiar-de-souza-pellas-projects.vercel.app/projects/fluxo/cover.jpg)](https://portifolio-henrique-aguiar-de-souza-pellas-projects.vercel.app/pt/projects/fluxo)

## ✨ Highlights

- **Clean Architecture + DDD** — framework-free domain layer, use cases as
  first-class citizens, repository pattern with dependency inversion.
- **Type-safe end to end** — TypeScript `strict` everywhere, zero `any`,
  type-checked lint rules.
- **Production concerns from day one** — structured logging with request
  correlation, fail-fast environment validation, liveness/readiness probes,
  global exception filter that never leaks internals, security headers.
- **Quality gates** — CI runs formatting, lint, typecheck, unit tests, e2e
  tests and builds on every push; Husky + commitlint enforce Conventional
  Commits locally.

## 🧱 Tech Stack

| Layer        | Technologies                                                                           |
| ------------ | -------------------------------------------------------------------------------------- |
| **Frontend** | Next.js 16 · React 19 · TypeScript · Tailwind CSS                                      |
| **Backend**  | NestJS 11 · Prisma · SQLite (local) · JWT · Swagger                                    |
| **Infra**    | GitHub Actions · Turborepo · pnpm workspaces                                           |
| **Quality**  | ESLint (type-checked) · Prettier · Husky · lint-staged · commitlint · Jest · Supertest |

## 🏛 Architecture

Monorepo with two applications:

```
fluxo/
├── apps/
│   ├── api/                  # NestJS — Clean Architecture
│   │   ├── src/
│   │   │   ├── domain/          # Entities, value objects, business rules
│   │   │   ├── application/     # Use cases + ports (repository interfaces)
│   │   │   ├── infrastructure/  # Prisma, config, logging (adapters)
│   │   │   ├── presentation/    # Controllers, filters, guards, pipes
│   │   │   └── shared/          # Cross-cutting primitives
│   │   └── prisma/              # Schema, migrations, seeds
│   └── web/                  # Next.js App Router
└── .github/workflows/        # CI pipeline
```

The dependency rule points inwards — `presentation → application → domain` —
and `infrastructure` implements the interfaces the inner layers define.
Domain exceptions are translated to HTTP responses at the boundary by a
global exception filter, so business rules stay framework-agnostic.

## 🚀 Getting Started

**Prerequisites:** Node.js 24 (also used in CI) and pnpm 11.10.0.

The checked-in Prisma schema uses SQLite. From the repository root:

```bash
pnpm install --frozen-lockfile
cp apps/api/.env.example apps/api/.env
pnpm --filter @fluxo/api prisma:migrate
pnpm dev
```

On PowerShell, use `Copy-Item apps/api/.env.example apps/api/.env` for the copy step.
Open [Fluxo](http://localhost:3000) or the [Swagger API docs](http://localhost:3001/docs).
The local API base URL is `http://localhost:3001/api/v1`.

### Try a sample expense

1. Register a local demo user and sign in.
2. Create an account named **Demo wallet**. Choose an expense category or create **Groceries**.
3. Create an expense named **Demo groceries** for **R$ 42,50** in the current month, using that account and category.
4. Check that the expense appears in **Lançamentos** and is reflected in that month's dashboard totals.
5. In **Lançamentos**, export the current month as CSV and look for **Demo groceries**.

### Useful scripts

```bash
pnpm dev          # all apps in watch mode (Turborepo)
pnpm build        # build all apps
pnpm lint         # lint all apps (zero warnings policy)
pnpm typecheck    # TypeScript across the monorepo
pnpm test         # unit tests
pnpm test:e2e     # end-to-end tests
pnpm format       # Prettier write
```

## 🔐 Environment Variables

See [`apps/api/.env.example`](apps/api/.env.example):

| Variable       | Description                                | Default                   |
| -------------- | ------------------------------------------ | ------------------------- |
| `NODE_ENV`     | Runtime environment                        | `development`             |
| `PORT`         | API port                                   | `3001`                    |
| `DATABASE_URL` | Prisma SQLite connection URL               | `file:./dev.db`           |
| `REDIS_URL`    | Redis connection string                    | `redis://localhost:6379`  |
| `CORS_ORIGIN`  | Allowed frontend origin                    | `http://localhost:3000`   |
| `JWT_SECRET`   | JWT signing secret (at least 8 characters) | provided in local example |

Environment is validated at boot with `class-validator` — the API refuses to
start with an invalid configuration.

## 🤝 Contributing

Commits follow [Conventional Commits](https://www.conventionalcommits.org)
(enforced by commitlint). Run `pnpm lint && pnpm test` before opening a PR.

## 📄 License

[MIT](LICENSE) © Henrique Pella
