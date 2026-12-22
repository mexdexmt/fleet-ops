# QG Financeiro — Autonomous 5-Agent Orchestration Playbook

> *"The machine does the hard work, something from the outside checks it, and someone who really understands the subject decides."*

**QG Financeiro** is a banking-grade **individual and family financial headquarters** built entirely through **Autonomous Multi-Agent Orchestration**. Five isolated specialist agents plan, code, test, build UI, and audit security in coordinated parallel stages, while the **Human Owner** operates strictly as **Product Owner and Stage & Security Reviewer** (approving milestones and security trade-offs without hand-coding).

---

## 1. Orchestration Philosophy: Separation of Concerns

Running a single agent end-to-end creates self-grading bias and context rot. Instead, QG Financeiro splits execution and verification across **5 strictly scoped agents**:

| Layer | Agents | What They Own | Why |
| :--- | :--- | :--- | :--- |
| **Spec & Contract** | `domain-architect` | `docs/specs/` — Domain rules, integer-cent math, ER schema, OpenAPI contracts. | Establishes one unambiguous single source of truth before anyone writes code. |
| **Autonomous Builders** | `backend-engineer`, `ui-builder` | `src/`, `db/`, Docker/CI (`backend-engineer`); `frontend/` (`ui-builder`). | Parallel backend + banking-UI delivery with zero file collisions. |
| **Independent Critics** | `qa-tester`, `appsec-auditor` | `tests/` (`qa-tester`); `docs/security/` (`appsec-auditor`, read-only on code). | Never let the builder grade its own math or security; critics block unsafe stages automatically. |
| **Human Decision Gate** | **Human Owner** | Stage sign-off, product priorities, and security risk acceptance. | Reviews stage reports and AppSec verdicts instead of manually coding boilerplate. |

---

## 2. The 5-Agent Squad

| # | Agent Prompt | Operating Mode | Core Responsibility | Tool / Edit Scope |
| :---: | :--- | :--- | :--- | :--- |
| **1** | [`01-domain-architect.md`](01-domain-architect.md) | Autonomous Spec Author | Double-entry ledger rules, integer-cent math, billing-cycle logic, ER schema, OpenAPI contracts. | `docs/specs/` only |
| **2** | [`02-backend-engineer.md`](02-backend-engineer.md) | Autonomous Backend & Infra Engineer | Builds Node.js/TS API, pure domain math, PostgreSQL 16 migrations, Docker/CI hardening, and security fixes. | `src/`, `db/`, Docker, CI |
| **3** | [`03-banking-ui-builder.md`](03-banking-ui-builder.md) | Autonomous Frontend Builder | Builds the calm, mobile-friendly bank-style UI strictly from the OpenAPI contract (with Privacy Mask mode). | `frontend/` only |
| **4** | [`04-qa-invariant-tester.md`](04-qa-invariant-tester.md) | Autonomous Test Engineer | Writes Jest unit, integration, concurrency, and installment-math tests directly from specs. | `tests/` only |
| **5** | [`05-appsec-privacy-auditor.md`](05-appsec-privacy-auditor.md) | Autonomous Adversarial Gatekeeper | Audits OWASP Top 10, BOLA/IDOR, race conditions, and Docker/PostgreSQL hardening; issues `PASS`/`BLOCK_STAGE`. | `docs/security/` only (read-only on code) |

---

## 3. Orchestration Workflow (Per Stage / Feature)

Every stage runs through **4 disciplined phases** combining sequential contract lock-in, parallel fan-out, closed-loop remediation, and a final Human Stage & Security Review:

```mermaid
flowchart TD
    GOAL["Human Owner: Stage Goal & Priorities"] --> A1["Phase 1: Agent 1 — Domain Architect (Spec, Math, ER Delta, OpenAPI)"]
    A1 -->|"Parallel Fan-Out"| A4["Phase 2A: Agent 4 — QA Tester (Writes TDD Red Financial Invariant Tests)"]
    A1 -->|"Parallel Fan-Out"| A3["Phase 2B: Agent 3 — Banking UI Builder (Builds UI Against OpenAPI + Mocks)"]
    A1 -->|"Parallel Fan-Out"| A2["Phase 2C: Agent 2 — Backend Engineer (Implements TS, SQL Migrations & Docker)"]
    A4 --> VERIFY["Run Full Typecheck, Build & Jest Suite"]
    A2 --> VERIFY
    VERIFY -->|"Parallel Critic Gate"| A5["Phase 3A: Agent 5 — AppSec Auditor (OWASP, BOLA, Race Conditions, Docker Audit)"]
    VERIFY -->|"Parallel Critic Gate"| QA2["Phase 3B: Agent 4 — QA Verification & Regression Lock"]
    A5 -->|"Findings (If Any)"| FIX["Closed-Loop Remediation: Agent 2 Patches -> Agent 5 Retests"]
    A5 -.->|"Regression Case"| QA2
    FIX --> WIRE["Phase 4: Agent 3 Wires UI to Live API"]
    WIRE --> HUMAN{"Human Owner: Stage & Security Sign-Off"}
    HUMAN -->|"APPROVE"| MERGE["Commit & Advance to Next Stage"]
```

### Closed-Loop Remediation Example
1. `domain-architect` emits the canonical spec & DDL (`docs/specs/`).
2. `qa-tester` generates 110+ TDD Red financial-invariant tests (`tests/`), while `appsec-auditor` runs an early threat model (`docs/security/`).
3. If `appsec-auditor` spots a spec flaw (e.g., cross-member idempotency collision in a `FAMILY` workspace), `domain-architect` patches the spec **before** code is written.
4. `backend-engineer` implements hardened Docker configs, PostgreSQL migrations, and TypeScript code until `npm test` turns 100% Green and `npm audit` is clean.
5. `qa-tester` and `appsec-auditor` run in parallel to verify every test and retest every security finding, handing a concise **Stage & Security Sign-Off Report** to the Human Owner.

---

## 4. MVP Architecture & Data Model

### Financial Engineering Foundations (Non-Negotiable)
- **Zero floating-point money:** Every amount is stored as a signed 64-bit integer in minor units (`amount_cents`). Every allocation rule is stored in integer **basis points** (`target_bps`, where `10000 = 100.00%`).
- **Double-entry integrity:** Every transaction writes balanced `ledger_entries` (`SUM(amount_cents) = 0`) in a single currency, enforced by deferred PostgreSQL triggers and immutability guards.
- **Day-1 Family Extensibility:** Even though MVP v1 prioritizes credit cards, *parcelas*, cash-flow forecasting, and allocation buckets, every core table is scoped by `workspace_id` (`PERSONAL` or `FAMILY`) and `visibility` (`PRIVATE` or `SHARED`) so shared household finances activate in Phase 2 with zero schema rewrite.

### Core Entity-Relationship Model

```mermaid
erDiagram
    USERS ||--o{ WORKSPACE_MEMBERS : belongs_to
    WORKSPACES ||--o{ WORKSPACE_MEMBERS : has
    WORKSPACES ||--o{ ACCOUNTS : owns
    WORKSPACES ||--o{ CREDIT_CARDS : owns
    WORKSPACES ||--o{ ALLOCATION_BUCKETS : defines
    WORKSPACES ||--o{ LEDGER_TRANSACTIONS : records

    LEDGER_TRANSACTIONS ||--|{ LEDGER_ENTRIES : contains
    ACCOUNTS ||--o{ LEDGER_ENTRIES : affects

    CREDIT_CARDS ||--o{ CARD_STATEMENTS : generates
    CREDIT_CARDS ||--o{ INSTALLMENT_PLANS : tracks
    INSTALLMENT_PLANS ||--|{ INSTALLMENT_ITEMS : splits_into
    CARD_STATEMENTS ||--o{ INSTALLMENT_ITEMS : bills

    ALLOCATION_BUCKETS ||--o{ SAVINGS_GOALS : funds

    WORKSPACES {
        uuid id PK
        text type "PERSONAL | FAMILY"
        text name
    }
    WORKSPACE_MEMBERS {
        uuid workspace_id FK
        uuid user_id FK
        text role "OWNER | PARTNER | VIEWER"
    }
    ACCOUNTS {
        uuid id PK
        uuid workspace_id FK
        text name
        text type "CHECKING | SAVINGS | INVESTMENT | CASH"
        text visibility "PRIVATE | SHARED"
    }
    CREDIT_CARDS {
        uuid id PK
        uuid workspace_id FK
        text name
        bigint limit_cents
        int closing_day "1..28"
        int due_day "1..28"
    }
    INSTALLMENT_PLANS {
        uuid id PK
        uuid card_id FK
        text description
        bigint total_cents
        int total_installments
        date purchase_date
    }
    INSTALLMENT_ITEMS {
        uuid id PK
        uuid plan_id FK
        uuid statement_id FK
        int installment_number
        bigint amount_cents
        date due_date
    }
    ALLOCATION_BUCKETS {
        uuid id PK
        uuid workspace_id FK
        text name
        int target_bps "Sum across active buckets = 10000"
    }
    SAVINGS_GOALS {
        uuid id PK
        uuid bucket_id FK
        text name
        bigint target_cents
        date target_date
    }
```

---

## 5. Phased Autonomous Delivery Plan

| Stage | Lead Agents | Key Deliverables | Human Gate |
| :--- | :--- | :--- | :--- |
| **M0 — Foundation, Docker & Pure Domain Core** | `domain-architect`, `backend-engineer`, `qa-tester`, `appsec-auditor` | Hardened Docker + PG16 least-privilege roles, Zod v4, strict TS, `/health` & `/health/ready`, pure `money.ts` + `billing-cycle.ts` (113+ tests Green), initial SQL migration `001_initial_schema.sql`, AppSec retest. | Review M0 Security Sign-Off & start Docker PG16 |
| **M1 — Auth, Workspaces & Double-Entry Ledger** | `backend-engineer`, `qa-tester`, `appsec-auditor` | Argon2id + JWT auth, `PERSONAL` workspace bootstrap, accounts, atomic double-entry transactions, idempotency replay/conflict, full integration & BOLA tests. | Review M1 API & Auth Security Gate |
| **M2 — Credit Cards, *Parcelas* & Cash-Flow Forecast** *(Priority 1)* | `domain-architect`, `backend-engineer`, `ui-builder`, `qa-tester`, `appsec-auditor` | Card limits, closing/due billing cycles, exact cent-split installments, 6–12 month monthly projection API + Bank-style Dashboard & Cards UI. | Review Forecast Accuracy & UI Demo |
| **M3 — Allocation Buckets, Goals & Production Hardening** *(Priority 2)* | All 5 Agents | Configurable `10000 bps` allocation buckets (e.g., `50% / 20% / 22% / 8%`), drift indicators, savings goal ETA, Allocation UI, full OWASP + Docker/Nginx hardening audit. | Final MVP v1 Production Sign-Off |
| **Phase 2 — Family Mode & Bank Imports** *(Post-MVP)* | All 5 Agents | Shared `FAMILY` workspace invites, `OWNER`/`PARTNER`/`VIEWER` RBAC, `PRIVATE` vs. `SHARED` views, CSV/OFX import + parser-injection AppSec audit. | Phase 2 Privacy & RBAC Sign-Off |
