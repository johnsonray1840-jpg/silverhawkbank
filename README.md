# Silverhawk Digital Banking Platform

> A full-stack, institutional-grade retail & corporate digital banking core built with **NestJS**, **TypeScript**, **Prisma ORM**, **MySQL 8**, **Socket.IO**, and a modular web portal. Engineered around a **double-entry general ledger**, **idempotent transaction processing**, **RBAC/permission guards**, and **OWASP-aligned security controls**.

[![Node.js](https://img.shields.io/badge/Node.js-20%2B_LTS-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![NestJS](https://img.shields.io/badge/NestJS-10.x-E0234E?logo=nestjs&logoColor=white)](https://nestjs.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Prisma](https://img.shields.io/badge/Prisma-5.x-2D3748?logo=prisma&logoColor=white)](https://www.prisma.io/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-0284c7.svg)](./LICENSE)

---

## Table of Contents

- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Core Engineering Highlights](#core-engineering-highlights)
- [Repository Structure](#repository-structure)
- [Tech Stack](#tech-stack)
- [Quick Start](#quick-start)
  - [Option 1: Docker Compose (Recommended)](#option-1-docker-compose-recommended)
  - [Option 2: Local Development](#option-2-local-development)
- [Environment Configuration](#environment-configuration)
- [API Documentation & Portals](#api-documentation--portals)
- [Architecture & Technical Docs](#architecture--technical-docs)
- [License](#license)

---

## Overview

**Silverhawk Digital Banking Platform** is a unified core banking system designed to model real-world financial infrastructure. Rather than mutating simple balance integers, every monetary movement—internal transfers, international wires, card settlements, loan disbursements, savings accruals, escrow releases, and payroll runs—flows through an **atomic, double-entry general ledger** with arbitrary-precision arithmetic (`Decimal.js`) and full auditability.

The platform serves two primary surfaces from a single deployable core:
1. **Customer Banking Portal (`/dashboard`)** — Multi-currency accounts, real-time FX conversion, domestic/international transfers, virtual & physical cards, target/fixed savings, loan origination, invoicing, escrow, and live notifications.
2. **Executive Admin & Compliance Console (`/admin`)** — Role-based operations center for Super Admins, Finance Managers, KYC Officers, Loan Officers, Support Agents, and Compliance Auditors.

---

## System Architecture

```mermaid
flowchart TB
    subgraph Client["Client Layer (frontend/)"]
        Web["Public Landing & Auth\n(/, /login, /register, /verify)"]
        Portal["Customer Banking Portal\n(/dashboard)"]
        Admin["Executive Admin Console\n(/admin)"]
    end

    subgraph Gateway["API Gateway & Security Layer (NestJS /api/v1)"]
        Headers["OWASP Security Headers & CSP"]
        Throttle["Rate Limiter (Throttler)"]
        Auth["JWT Auth + RBAC Permissions Guard"]
        Idem["Idempotency Key Interceptor"]
        Envelope["Response Envelope & Global Exception Filter"]
    end

    subgraph Core["Modular Domain Engine (35+ NestJS Modules)"]
        Accounts["Accounts, Currencies & FX"]
        Payments["Transfers, Deposits, Withdrawals & Payment Adapters"]
        Ledger["Double-Entry General Ledger\n(ACID + Decimal.js)"]
        Treasury["Savings, Loans, Cards, Escrow, Payroll, Invoicing & Hedging"]
        Risk["KYC Vault, AML/Compliance, Audit Logs & Open Banking"]
        Comms["Socket.IO Real-Time Events, Webhooks & SMTP/API Mailer"]
    end

    subgraph Data["Persistence & Background Jobs"]
        Prisma["Prisma ORM"]
        MySQL[("MySQL 8.0 (InnoDB)")]
        Cron["Scheduled Jobs\n(Interest Accrual, Loan Repayment, FX Sync)"]
    end

    Web & Portal & Admin --> Headers --> Throttle --> Auth --> Idem --> Envelope
    Envelope --> Accounts & Payments & Treasury & Risk & Comms
    Accounts & Payments & Treasury --> Ledger
    Ledger & Risk & Comms --> Prisma --> MySQL
    Cron --> Core
```

---

## Core Engineering Highlights

- **Double-Entry General Ledger (`LedgerModule`)**: Every credit has a corresponding balanced debit across system Chart of Accounts (`ASSET`, `LIABILITY`, `EQUITY`, `REVENUE`, `EXPENSE`) wrapped in Prisma interactive transactions with `Decimal.js` to eliminate floating-point drift.
- **Idempotency Protection (`IdempotencyInterceptor`)**: Supports `Idempotency-Key` / `X-Idempotency-Key` headers on mutating financial endpoints to prevent duplicate debits on network retries.
- **Defense-in-Depth Authentication & Security**:
  - **Argon2** password & transaction PIN hashing, **JWT** access/refresh token rotation, **6-digit Email/2FA OTP**, **Passkeys**, and scoped **API Keys**.
  - **RBAC & Fine-Grained Permissions** (`SUPER_ADMIN`, `ADMIN`, `FINANCE_MANAGER`, `KYC_OFFICER`, `LOAN_OFFICER`, `SUPPORT_AGENT`, `AUDITOR`, `CUSTOMER`).
  - **OWASP Security Middleware**: Strict `Content-Security-Policy`, `HSTS`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Permissions-Policy`, and strict `ValidationPipe` DTO whitelisting.
- **Multi-Rail Payments & Webhooks**: Pluggable adapter architecture supporting internal ledger transfers, bank wires, Stripe, Paystack, and Flutterwave with signature verification and outbound webhook subscriptions.
- **Real-Time Event Streaming**: Authenticated **Socket.IO** gateway (`EventsModule`) for instant balance updates, transaction alerts, and live admin notifications.
- **Resilient Transactional Email**: Dual-path mailer supporting direct REST API and universal **Nodemailer SMTP** with automatic fail-safe logging so delivery issues never crash auth or settlement flows.
- **Automated Financial Operations (`CronModule`)**: Scheduled interest accrual, loan repayment processing, recurring transfers, and system health monitoring.

---

## Repository Structure

```text
silverhawkbank/
├── backend/                        # NestJS + Prisma + MySQL Core Banking API
│   ├── prisma/
│   │   ├── schema.prisma           # Relational banking & double-entry ledger schema
│   │   └── seed.ts                 # Development & demo data seeder (COA, roles, FX, users)
│   ├── scripts/                    # Operational utilities (admin bootstrap, banking simulator)
│   ├── src/
│   │   ├── common/                 # Global guards, interceptors, filters, middleware, utils
│   │   ├── database/               # Prisma service & lifecycle management
│   │   ├── modules/                # 35+ domain-isolated NestJS feature modules
│   │   ├── app.module.ts           # Root application module & global DI providers
│   │   └── main.ts                 # Bootstrap, OWASP headers, CORS, Swagger & static router
│   ├── test/                       # Automated verification test suite
│   ├── Dockerfile                  # Multi-stage Alpine production image (unprivileged user)
│   ├── ecosystem.config.js         # PM2 cluster mode configuration
│   └── .env.example                # Environment variable template
├── frontend/                       # Web Banking Portal, Admin Console & Static Assets
│   ├── index.html                  # Public institutional landing page
│   ├── dashboard.html              # Customer digital banking workspace
│   ├── admin.html                  # Executive operations & compliance console
│   ├── login.html / register.html  # Authentication, OTP verification & password recovery
│   ├── images/                     # Visual assets
│   ├── storage/                    # Brand logos & public media
│   └── temp/                       # Modular JS API client, site config, CSS & fonts
├── docs/                           # Deep-dive technical documentation
│   ├── BACKEND_ARCHITECTURE.md     # Service boundaries, ledger design & module breakdown
│   ├── DATABASE_ARCHITECTURE.md    # ER design, indexing & ACID transaction guarantees
│   ├── FRONTEND_API_REQUIREMENTS.md# Client-server contract & payload specifications
│   ├── FRONTEND_ROUTE_MAP.md       # Route inventory & user journeys
│   └── DEPLOYMENT.md               # Production Docker, VPS/PM2, Nginx & backup runbook
├── docker-compose.yml              # Full-stack local/production orchestration (MySQL + API)
├── package.json                    # Root convenience scripts for backend & database ops
├── LICENSE                         # MIT License
└── README.md
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend Framework** | NestJS 10, TypeScript 5, Express |
| **Database & ORM** | MySQL 8.0 (InnoDB), Prisma ORM 5 |
| **Financial Math** | `decimal.js` (fixed-precision monetary calculations) |
| **Security & Auth** | Argon2, Passport JWT, RBAC Guards, Throttler, OWASP Headers |
| **Real-Time & Async** | Socket.IO, `@nestjs/schedule`, Nodemailer SMTP / REST Mailer |
| **API Specification** | OpenAPI 3.0 / Swagger UI (`/api/docs`) |
| **Frontend** | HTML5, Tailwind CSS, Alpine.js, Modular Vanilla JS API Client |
| **Infrastructure** | Docker (multi-stage Alpine + `dumb-init`), Docker Compose, PM2, Nginx |

---

## Quick Start

### Option 1: Docker Compose (Recommended)

Run the full stack (MySQL 8.0 + NestJS Core API + Frontend) with a single command:

```bash
# 1. Start MySQL and the API server
docker compose up -d --build

# 2. Push the Prisma schema to MySQL
docker compose exec api npx prisma db push

# 3. Seed Chart of Accounts, currencies, roles, and demo accounts
docker compose exec api npm run prisma:seed
```

The platform will be live at **`http://localhost:3000`**.

---

### Option 2: Local Development

**Prerequisites:** Node.js `v20+`, MySQL `8.0+`.

```bash
# 1. Install backend dependencies
npm run install:all

# 2. Configure environment variables
cp backend/.env.example backend/.env
# Edit backend/.env with your local DATABASE_URL and secrets

# 3. Generate Prisma client, push schema, and seed initial data
npm run db:generate
npm run db:push
npm run db:seed

# 4. Start the development server (with hot-reload)
npm run dev
```

---

## Environment Configuration

All runtime configuration is managed via `backend/.env` (see [`backend/.env.example`](./backend/.env.example)).

| Variable | Description |
| :--- | :--- |
| `PORT` | HTTP server port (default: `3000`) |
| `DATABASE_URL` | MySQL 8 connection string (`mysql://user:pass@host:3306/db`) |
| `JWT_SECRET` / `JWT_REFRESH_SECRET` | Cryptographic secrets for access & refresh tokens |
| `ENCRYPTION_KEY` | 64-character hex key (32 bytes) for PII & sensitive payload encryption |
| `ALLOWED_ORIGINS` | Comma-separated CORS whitelist for production |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM` | Standard SMTP relay configuration for transactional emails |
| `RESEND_API_KEY` | Optional Resend REST API key (falls back to SMTP or fail-safe logger) |
| `STRIPE_SECRET_KEY`, `PAYSTACK_SECRET_KEY`, `FLUTTERWAVE_SECRET_KEY` | Optional external payment rail credentials |

---

## API Documentation & Portals

Once running locally (default port `3000`):

- **Public Landing Page**: `http://localhost:3000/`
- **Customer Banking Portal**: `http://localhost:3000/dashboard`
- **Executive Admin Console**: `http://localhost:3000/admin`
- **REST API Base URL**: `http://localhost:3000/api/v1`
- **Interactive Swagger Docs**: `http://localhost:3000/api/docs`
- **Health Check Endpoint**: `http://localhost:3000/api/v1/health`

---

## Architecture & Technical Docs

Detailed engineering specifications are maintained in [`docs/`](./docs/):

- [**Backend Architecture**](./docs/BACKEND_ARCHITECTURE.md) — Module boundaries, ledger design, and service patterns
- [**Database Architecture**](./docs/DATABASE_ARCHITECTURE.md) — Relational schema, indexing, and double-entry constraints
- [**Frontend API Requirements**](./docs/FRONTEND_API_REQUIREMENTS.md) — Endpoint contracts and response envelopes
- [**Frontend Route Map**](./docs/FRONTEND_ROUTE_MAP.md) — Page inventory and navigation flows
- [**Production Deployment Runbook**](./docs/DEPLOYMENT.md) — Docker, VPS/PM2, Nginx TLS proxy, and MySQL backups

---

## License

This project is licensed under the [MIT License](./LICENSE).
