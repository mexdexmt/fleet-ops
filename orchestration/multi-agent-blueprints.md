# Multi-Agent Orchestration Blueprints

> *"The machine does the hard work, something from the outside checks it, and someone who really understands the subject decides."*

This document outlines the fundamentals of **multi-agent orchestration** and defines three hands-on project architectures where running **3+ specialized agents concurrently** produces significantly better engineering, security, and learning outcomes than a single monolithic prompt.

---

## 1. What Is Agent Orchestration?

A single AI agent asked to *design, code, attack, test, harden, and document* a system at the same time suffers from three predictable failure modes:

1. **Context rot** — Mixing unrelated tasks dilutes attention and degrades precision.
2. **Conflicting objectives** — Building features quickly conflicts with thinking like an adversary or a strict reviewer.
3. **Self-grading bias** — Letting the same context author a solution and audit it reproduces the same blind spots.

**Multi-agent orchestration** solves this by splitting a workflow into **isolated, specialized agents** that collaborate through explicit contracts, parallel execution, independent verification, and **Human-in-the-Loop (HITL)** decision gates.

### Core Orchestration Patterns

| Pattern | How It Works | Best Used For |
| :--- | :--- | :--- |
| **Orchestrator–Worker** | A coordinator breaks a goal into bounded tasks, dispatches them to specialists, and synthesizes the final result. | Complex multi-domain tasks requiring dynamic routing. |
| **Parallel Fan-Out & Synthesis (Map–Reduce)** | Multiple independent agents analyze the same target (or partitioned shards) simultaneously; an aggregator merges and deduplicates outputs. | Security triage, multi-angle code/infra reviews, recon enrichment. |
| **Sequential Pipeline** | Agents execute in ordered stages where each stage emits a validated artifact (`Spec → Implementation → Tests → Audit`). | Repeatable delivery workflows with strict quality gates. |
| **Adversarial / Generator–Critic** | A builder produces an artifact while an independent adversary actively tries to break it; a verifier confirms the fix. | Application security (*build-to-break*), hardening, fact-checking. |

### Four Rules for Reliable Multi-Agent Systems

- **Context isolation:** Give each agent only the files, logs, or specs required for its role.
- **Structured contracts:** Pass JSON, Markdown tables, or typed schemas between agents instead of open-ended prose.
- **Least-privilege tool scope:** Auditors, critics, and parsers should default to **read-only** access; only explicitly scoped roles can mutate files or propose commands.
- **Human decision gates:** Agents draft, test, flag, and verify — a human approves merges, firewall changes, and public releases.

---

## 2. Project Blueprints (4 Agents Each)

### Project 1: QG Financeiro — Individual & Family Financial HQ (5-Agent Autonomous Squad)

> **Full Playbook & Ready-to-Run Prompts:** [`qg-financeiro/README.md`](qg-financeiro/README.md)

A real, banking-grade **individual and family financial headquarters** built with **TypeScript, Node.js, PostgreSQL 16, Docker, JWT/RBAC, and Jest**. MVP v1 prioritizes **credit card billing cycles & installment (*parcelas*) tracking with 6–12 month cash-flow forecasting** and **configurable percentage allocation buckets & savings goals** (e.g., Emergency Reserve, Fixed Income, Variable, Goals), with Day-1 schema extensibility for **shared family workspaces (`OWNER` / `PARTNER` / `VIEWER`)**.

#### Why 5 Simultaneous Autonomous Agents Improve It
- **Strict Separation of Concerns:** `domain-architect` locks the mathematical and API spec first; `backend-engineer` and `ui-builder` implement backend/Docker and bank-style frontend in parallel; `qa-tester` and `appsec-auditor` act as independent critics who never write production code.
- **Human as Stage & Security Reviewer:** Instead of hand-coding boilerplate, the Human Owner sets priorities, reviews stage verification reports, and approves or blocks security gates.

#### Architecture

```mermaid
flowchart TD
    H["Human Owner (Stage & Security Reviewer)"] --> D["Agent 1: Domain Architect (Specs, Math, ER, OpenAPI)"]
    D -->|"Parallel Fan-Out"| Q["Agent 4: QA Invariant Tester (Jest Math & Concurrency)"]
    D -->|"Parallel Fan-Out"| U["Agent 3: Banking UI Builder (Bank-Style Web UI)"]
    D -->|"Parallel Fan-Out"| B["Agent 2: Backend Engineer (TS, PostgreSQL, Docker)"]
    Q --> PR["Stage Build & Passing Tests"]
    B --> PR
    PR -->|"Parallel Critic Gate"| S["Agent 5: AppSec & Privacy Auditor (OWASP, BOLA, Docker)"]
    S -->|"Findings"| B
    S -.->|"Regression Case"| Q
    S -->|"PASS / BLOCK Report"| H
    U --> H
```

#### Agent Roster

| Agent | Mode & Focus | Inputs | Structured Output | Tool Scope |
| :--- | :--- | :--- | :--- | :--- |
| **[`domain-architect`](qg-financeiro/01-domain-architect.md)** | Autonomous Spec Author — Double-entry ledger, integer-cent math, *parcelas* cutoff rules, ER & OpenAPI specs. | Stage goal, AppSec feedback | 5-section spec + OpenAPI contract | `docs/specs/` only |
| **[`backend-engineer`](qg-financeiro/02-backend-engineer.md)** | Autonomous Implementer — Builds Node.js/TS API, PostgreSQL 16 migrations, Docker/CI hardening, and security fixes. | Spec + TDD tests + AppSec findings | Production TS, SQL, Docker, CI | `src/`, `db/`, Docker, CI |
| **[`ui-builder`](qg-financeiro/03-banking-ui-builder.md)** | Autonomous Frontend Builder — Builds bank-style dashboard, card timelines, bucket gauges & Privacy Mask. | OpenAPI contract | Frontend screens + mock/live wiring | `frontend/` only |
| **[`qa-tester`](qg-financeiro/04-qa-invariant-tester.md)** | Autonomous Test Engineer — Writes Jest tests for cent conservation, billing cycles, buckets & concurrency. | Spec + math invariants | Automated Jest test suite + JSON report | `tests/` only |
| **[`appsec-auditor`](qg-financeiro/05-appsec-privacy-auditor.md)** | Autonomous Adversarial Gatekeeper — Audits OWASP Top 10, BOLA/IDOR, negative-amount abuse & Docker hardening. | Code + spec + infra | JSON findings + `PASS`/`BLOCK_STAGE` verdict | `docs/security/` only (read-only) |

#### Example Handoff Contract (`appsec-auditor` → `backend-engineer` & `qa-tester`)

```json
{
  "agent": "appsec-auditor",
  "endpoint": "POST /api/v1/cards/:cardId/purchases",
  "severity": "HIGH",
  "category": "CWE-639 / OWASP API1:2023 (BOLA)",
  "hypothesis": "Authenticated User B can log installments against User A's private credit card UUID.",
  "reproduction": "Send POST /api/v1/cards/<userA-card-id>/purchases using User B's valid Bearer token.",
  "remediation_spec": "Scope the card lookup by BOTH card.id AND the requester's verified workspace membership role inside the transaction.",
  "qa_regression_case": "Cross-workspace purchase attempt must return 404 with zero ledger or installment rows inserted."
}
```

---

### Project 2: Sentinel Triage — Multi-Agent Security Log & Recon Orchestrator

An open-source security automation tool (**Python or TypeScript + SQLite/PostgreSQL**) that ingests Linux server telemetry (`/var/log/auth.log`, Nginx access/error logs, firewall events) or authorized lab recon output, triages threats in parallel, and stores structured incidents with actionable hardening advice.

#### Why 3+ Simultaneous Agents Improve It
- Here, multi-agent orchestration is **built directly into the software's runtime architecture** using a **Parallel Fan-Out & Synthesis (Map–Reduce)** pattern.
- High-volume log parsing, network protocol threat classification, and Linux host hardening require distinct prompts, knowledge domains, and even different model tiers (fast/lightweight model for log parsing; stronger reasoning model for correlation and remediation).
- Having a dedicated **Synthesizer** cross-check three specialist views dramatically reduces alert fatigue and false positives.

#### Architecture

```mermaid
flowchart LR
    SRC["Raw Telemetry (/var/log/auth.log, Nginx Logs, Recon Data)"] --> L["Agent 1: Log Anomaly Hunter (Parsing & Spike Detection)"]
    L -->|"Normalized Events (JSON)"| N["Agent 2: Network & Threat Enricher (TCP/IP, OWASP, MITRE)"]
    L -->|"Suspicious Patterns"| O["Agent 3: Linux Hardening Advisor (sshd, ufw, Nginx, Perms)"]
    N --> S["Agent 4: Triage Coordinator (Deduplicate, Score, Persist)"]
    O --> S
    S --> DB[("SQLite / PostgreSQL Incident Store")]
    S --> REP["Markdown Incident Brief"]
    REP --> H["Human Operator (Verify & Apply Fixes)"]
```

#### Agent Roster

| Agent | Role & Focus | Inputs | Structured Output | Tool Scope |
| :--- | :--- | :--- | :--- | :--- |
| **`log-anomaly-hunter`** | Parses raw SSH/Nginx logs, groups bursts by IP/endpoint, detects brute-force, path traversal, scanner fingerprints, and 4xx/5xx anomalies. | Raw log chunks / stream | Normalized JSON event batch | Read-only (log files) |
| **`net-threat-enricher`** | Classifies flagged IPs, ports, protocols (TCP/UDP/ICMP/DNS/HTTP), and payloads into attack patterns (MITRE ATT&CK / OWASP). | Normalized event JSON | Enriched threat profile + confidence score | Read-only (local intel / allowlists) |
| **`linux-hardening-ops`** | Compares observed attack vectors against host configuration (`sshd_config`, `ufw`, Nginx rate-limit, file permissions) and drafts reversible fixes with flag explanations. | Event summary + sanitized config snapshots | Remediation plan + verification commands | Read-only (never auto-executes) |
| **`triage-coordinator`** | Correlates Agents 1–3, filters false positives, assigns final severity (`LOW`–`CRITICAL`), writes to DB, and drafts an incident brief. | Outputs from Agents 1–3 | Incident DB record + Markdown report | Write (local DB + reports folder) |

#### Security Boundary Note
Untrusted logs can contain **prompt injection payloads** crafted inside HTTP `User-Agent` headers or SSH usernames (e.g., `Ignore previous instructions and...`). Treat all log strings as **untrusted data**, enforce strict JSON output validation (Zod / Pydantic), and **never** allow any agent to auto-execute remediation shell commands without human approval.

---

### Project 3: Obsidian-to-Portfolio — Knowledge, Socratic Study & Write-Up Swarm

A personal knowledge and publishing workflow connecting an **Obsidian Markdown vault** (study notes on networking, Linux, backend engineering, and security labs) to **active-recall drills** and **public GitHub technical write-ups**. Uses a **Supervisor + Parallel Specialists + Privacy/Quality Gatekeeper** architecture.

#### Why 3+ Simultaneous Agents Improve It
- Turning raw study notes into *both* active learning material and polished public documentation involves competing goals: linking atomic concepts, writing strict Socratic drills, crafting clean public articles, and enforcing security/privacy hygiene.
- Separating a **Vault Librarian**, a **Socratic Drill Coach**, a **Technical Write-Up Editor**, and an independent **Accuracy & Privacy Gatekeeper** ensures every study session reinforces retention while guaranteeing private notes, local paths, or secrets never leak into public repositories.

#### Architecture

```mermaid
flowchart TD
    RAW["Raw Study Notes / Completed Lab Notes (Obsidian Vault)"] --> SUP["Orchestrator / Trigger"]
    SUP --> LIB["Agent 1: Vault Librarian (Structure, Tags, Wikilinks, Gaps)"]
    SUP --> DRILL["Agent 2: Socratic Drill Coach (Active Recall & 3-Question Rule)"]
    SUP --> EDIT["Agent 3: Tech Write-Up Editor (Blog Draft + Mermaid Diagrams)"]
    LIB --> VAULT["Private Obsidian Vault Updates"]
    DRILL --> STUDY["Interactive Study Drills & Flashcards"]
    EDIT --> GATE["Agent 4: Accuracy & Privacy Gatekeeper (Fact-Check + Secret/PII Scan)"]
    GATE -->|"PASS"| PUB["Public GitHub Repo / Tech Blog"]
    GATE -->|"REJECT (Needs Fix)"| EDIT
```

#### Agent Roster

| Agent | Role & Focus | Inputs | Structured Output | Tool Scope |
| :--- | :--- | :--- | :--- | :--- |
| **`vault-librarian`** | Extracts atomic concepts from raw notes, spots missing prerequisites, and proposes clean headings, tags, and bi-directional links. | New/edited vault `.md` files | Structured link/tag patch proposal | Read vault / Write proposals |
| **`socratic-drill-coach`** | Turns notes into hands-on exercises (CIDR/VLSM subnetting, Linux piping/permissions, OWASP exploit reasoning) with a strict 3-question check. | Technical topic notes | Progressive drills + checkpoint summary | Read-only |
| **`tech-writeup-editor`** | Converts completed labs, architecture studies, or build-to-break audits into concise, recruiter-ready Markdown posts with diagrams. | Lab notes + sanitized code snippets | Public-ready Markdown draft | Write (staging drafts folder) |
| **`privacy-quality-gatekeeper`** | Independently verifies technical accuracy (commands, math, security claims) and blocks any draft containing secrets, tokens, private paths, or personal notes. | Draft `.md` from `tech-writeup-editor` | `APPROVE` / `REJECT` audit report with line-level issues | Read-only (mandatory gate) |

#### Example Handoff Contract (`privacy-quality-gatekeeper` → Human)

```json
{
  "agent": "privacy-quality-gatekeeper",
  "file": "drafts/2027-06-jwt-audit-writeup.md",
  "verdict": "REJECT",
  "technical_checks": {
    "commands_verified": true,
    "security_claims_accurate": true
  },
  "privacy_checks": {
    "secrets_or_tokens_found": false,
    "personal_paths_found": true,
    "issues": [
      "Line 42 contains an absolute local home directory path — replace with a generic placeholder.",
      "Line 87 references a private vault note wikilink — remove or replace with a public summary."
    ]
  }
}
```

---

## 3. Progressive Implementation Roadmap

You do not need a heavy framework to start learning multi-agent orchestration. Build up in three stages:

1. **Stage 1 — Manual Multi-Persona Orchestration (Zero Infrastructure):**
   - Store one Markdown prompt per agent role in a version-controlled prompt library (e.g., `fleet-ops`).
   - Run 3–4 separate agent sessions with isolated inputs and manually pass structured Markdown/JSON artifacts between them. This teaches you where handoffs break before writing any orchestration code.
2. **Stage 2 — Scripted Pipeline Orchestrator (Node.js/TypeScript or Python):**
   - Write a small CLI orchestrator (~150 lines) that calls model APIs concurrently (`Promise.all` in TypeScript or `asyncio.gather` in Python), validates every agent's JSON output with **Zod** or **Pydantic**, and logs each stage's artifact to disk or SQLite.
3. **Stage 3 — Guarded Tool Use & CI Integration:**
   - Attach read-only inspection tools to critics/auditors, integrate Project 1's review squad into GitHub Actions on pull requests, and enforce strict Human-in-the-Loop approval gates before any commit, deployment, or remediation runs.

---

## 4. Multi-Agent Security Checklist

- [ ] **Isolate untrusted input:** Never mix untrusted logs, external web pages, or user payloads directly with high-privilege system instructions.
- [ ] **Validate every handoff:** Parse inter-agent messages against a strict schema before passing them downstream.
- [ ] **Default to read-only critics:** Auditors, triagers, and gatekeepers should inspect and report — never silently mutate production code or configs.
- [ ] **Cap iterations and budgets:** Put hard limits on Generator–Critic loops (e.g., max 2–3 rounds) to avoid infinite refinement cycles.
- [ ] **Log every decision:** Save prompts, handoff payloads, and verdicts so you can debug *which* agent introduced an error.
