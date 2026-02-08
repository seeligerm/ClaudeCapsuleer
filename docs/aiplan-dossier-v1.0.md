# AIPLAN Dossier v1.0 — AI Tooling Stack and Rollout Plan

| Field             | Value                                              |
| ----------------- | -------------------------------------------------- |
| **Version**       | 1.0                                                |
| **Date**          | 08 Feb 2026                                        |
| **Author**        | Sophia (AIPLAN copilot)                            |
| **Reviewers**     | Marcus, Hans, Willem, Don                          |
| **Next review**   | 08 Mar 2026                                        |
| **Next decision** | Marcus — choose LLM provider strategy by 18 Feb 2026 |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Context and Assumptions](#2-context-and-assumptions)
3. [Tooling Stack Blueprint](#3-tooling-stack-blueprint)
4. [Immediate Rollout (0–14 Days)](#4-immediate-rollout-014-days)
5. [Near-Term Rollout (2–6 Weeks)](#5-near-term-rollout-26-weeks)
6. [Phased Roadmap](#6-phased-roadmap)
7. [Sector Fit](#7-sector-fit)
8. [Open Decisions](#8-open-decisions)
9. [Risks and Mitigations](#9-risks-and-mitigations)
10. [Actions](#10-actions)
11. [KPIs and Measurement](#11-kpis-and-measurement)
12. [Evidence Log](#12-evidence-log)
13. [Appendix](#13-appendix)

---

## 1. Executive Summary

AIPLAN can roll out immediately as a productized services engine using **VirtuGrow as the SMB GTM and client-ops backbone**, plus a lightweight **governance and evidence kit** that we own.

Running AIPLAN at a professional standard requires a deliberate tooling stack across six domains:

| # | Domain                          | Primary Owner |
|---|---------------------------------|---------------|
| 1 | GTM and CRM                     | VirtuGrow     |
| 2 | Delivery Operations             | AIPLAN team   |
| 3 | AI Lifecycle and LLMOps         | AIPLAN team   |
| 4 | Data and Integrations           | AIPLAN team   |
| 5 | Governance, Risk, and Security  | AIPLAN team   |
| 6 | Measurement and Reporting       | AIPLAN team   |

**Strategic principle:** do not build a heavy platform first. Ship a repeatable "Evidence-first AI Adoption System" in 2–6 weeks, then expand the platform only when we have repeatable demand.

---

## 2. Context and Assumptions

### What VirtuGrow Is

VirtuGrow is strong at SMB growth operations: CRM, funnels, marketing automation, social media management, appointment booking, and dashboards.

### What VirtuGrow Is Not

It is not a governance or audit platform. It does not cover AI risk management, evaluation harnesses, or evidence vault operations.

### Key Assumptions

- Primary near-term clients are SMB and mid-market teams who want practical AI adoption with minimal overhead.
- AIPLAN must support EU-first governance expectations without forcing enterprise tools on SMBs.
- We treat AI as a lifecycle with controls, not as a collection of prompts.
- AIPLAN's differentiation depends on repeatability, measurable ROI, and governance that survives audits.

---

## 3. Tooling Stack Blueprint

### 3.1 GTM and CRM (Front Office)

**Purpose:** Acquire leads, qualify, manage pipeline, book calls, nurture, manage client communications.

**Default tool:** VirtuGrow.

**What VirtuGrow covers well:**

- CRM and centralized client records
- Funnels, landing pages, lead capture
- Automated email and workflow follow-up
- Appointment booking
- Multi-channel comms (inbox concept)
- Dashboards and basic reporting
- Social media management

**Gaps to close:**

| Gap                                         | Priority |
| ------------------------------------------- | -------- |
| Message approvals for AI-driven outbound    | High     |
| Change logs and evidence exports as SOP     | High     |
| AIPLAN-branded intake and scoring method    | Medium   |

---

### 3.2 Delivery Operations (Delivery OS)

**Purpose:** Plan work, track delivery, manage tasks, coordinate stakeholders, store artifacts.

**Required capabilities:** project templates, RACI, risk register, action registers, meeting reports, decision logs, client workspace structure.

**Minimal tool set:**

| Function         | Tool                                         |
| ---------------- | -------------------------------------------- |
| Project mgmt     | ClickUp or equivalent                        |
| Documentation    | Google Drive + Docs (or Notion / Confluence) |
| Knowledge base   | Obsidian vault (internal) or Notion (shared)  |
| Communications   | Email + shared channels                      |

**Deliverables we own:**

- AIPLAN Delivery Playbook (Strategy, Build, Govern, Scale)
- Standard meeting report format
- "Done" definitions per package

---

### 3.3 AI Lifecycle and LLMOps (Core Differentiator)

**Purpose:** Make AI systems reliable, safe, measurable, and reproducible across clients.

**Required capabilities:**

- Prompt library with versioning
- Evaluation harness with test suites
- Human approval gates for high-impact actions
- Red-team tests for prompt injection and leakage
- Cost tracking and performance logging
- Multi-model strategy (routing and fallback)

**Minimal tool set:**

| Function         | Tool                                    |
| ---------------- | --------------------------------------- |
| Prompt/policy    | Git repo with semantic versioning       |
| Evaluation       | Python harness with fixed test cases    |
| LLM gateway      | Abstraction layer for multi-provider    |
| Secrets          | Dedicated secrets manager for API keys  |

**AI control pattern (non-negotiable defaults):**

1. Read-only actions by default.
2. Constrain tools available to any agent.
3. Log every action and output used downstream.
4. Use approval steps before irreversible actions.

---

### 3.4 Data and Integrations

**Purpose:** Connect client systems, standardize intake, make outcomes measurable.

**Required capabilities:** connectors (CRM, email, docs, ERP), lightweight data layer, data contracts, basic lineage for critical transforms.

**Minimal tool set:**

| Function       | Tool                                     |
| -------------- | ---------------------------------------- |
| Automation     | n8n or similar                           |
| Database       | Postgres                                 |
| Document store | Client-controlled where possible         |
| Vector search  | Optional for RAG; only when needed       |

---

### 3.5 Governance, Risk, and Security

**Purpose:** Meet regulatory expectations, reduce risk, create evidence.

**Required capabilities:**

- AI Management System structure (policies, roles, reviews)
- Risk assessment and treatment log
- Model and prompt change management
- Security controls for LLM apps (prompt injection, excessive agency)
- Incident playbook and escalation
- Audit evidence vault and coverage tracking

**Minimal tool set:**

- Governance templates (policy pack, model card template, risk and controls matrix)
- Evidence log system (simple CRUD; can start in markdown/CSV)
- Access control policy and SOP

**When to add specialized tools:**

- When clients require certifications or formal audits
- When evidence volume exceeds manual handling
- When SSO, DLP, or SOC tooling becomes necessary

---

### 3.6 Measurement and Reporting (Scorecard)

**Purpose:** Quantify maturity and ROI.

**Required capabilities:** baseline collection, quarterly score snapshots, KPI catalog and rubric, reports exportable to PDF/CSV.

**Minimal tool set:**

- Scorecard rubric in repo
- Snapshot data store (database or spreadsheets)
- Automated report generation

---

## 4. Immediate Rollout (0–14 Days)

### 4A. Productized Offers in VirtuGrow

Three offers, each with: landing page + lead form, booking page + confirmation workflows, email follow-up sequence, pipeline stages with acceptance criteria.

| Offer                       | Duration         |
| --------------------------- | ---------------- |
| AI Act Assessment           | 2 weeks          |
| Policy Fast-Start           | 2 weeks          |
| Value Sprint                | 10 business days |

### 4B. Governance-in-a-Box Pack (AIPLAN-owned)

- AI policy baseline
- Risk register template
- Risk and controls matrix
- Model card template
- Incident playbook
- Training matrix

### 4C. Evidence and Audit Starter

- Evidence log template (markdown + CSV)
- Export SOP (monthly)
- Decision log template

### 4D. Evaluation Harness v1

- 20–40 test prompts per use case
- Expected outputs and failure modes
- Regression tests for prompt edits

---

## 5. Near-Term Rollout (2–6 Weeks)

- Scorecard v1: maturity snapshot + KPI baseline capture
- Lightweight client "evidence vault" structure and naming conventions
- Standard onboarding and delivery checklists
- First integration automations (calendar, doc store, basic reporting)

---

## 6. Phased Roadmap

### Phase 1 — Productized Services Engine (Now–6 Weeks)

**Goal:** Ship repeatable delivery with measurable outcomes.

- VirtuGrow GTM templates live
- Governance pack v1 in repo
- Evidence log SOP operational
- Scorecard baseline process established
- Eval harness used on every AI-enabled workflow

### Phase 2 — Evidence Vault + Scorecard MVP (6–12 Weeks)

**Goal:** Reduce friction and increase defensibility.

- Web UI for evidence log and scorecard snapshots
- RBAC roles: Admin, Delivery, Client Viewer
- Export packs for audits
- Automated reporting

### Phase 3 — Controlled Agentic Execution (3–6 Months)

**Goal:** Safe automation with approvals.

- Tool-restricted agents with approval gates
- Audit trail for every tool call
- Incident and rollback processes
- Expanded eval harness and red teaming

### Phase 4 — Sector Expansion and Partnerization (6–12 Months)

**Goal:** Scale offers and delivery capacity.

- Sector playbooks and use-case libraries
- Partner network: legal, security, MSPs, domain tool vendors
- Optional deeper data layer for multi-system KPI measurement

---

## 7. Sector Fit

### Strong Near-Term Sectors (VirtuGrow sweet spot)

- Professional services (consultants, agencies)
- Training and coaching
- Local services and trades
- SMB SaaS and online business
- Real estate (client pipeline heavy)

### Sectors Requiring Additional Tooling Early

- Regulated industries and safety-critical contexts
- Multi-system data environments where ROI must come from operational systems
- Organizations requiring formal attestations or advanced security controls

---

## 8. Open Decisions

Three decisions that affect compliance, security, and cost. Each must be resolved before Phase 2.

### Decision 1: LLM Provider Strategy

| Option                         | Speed | Resilience | Data Control | Lock-in Risk |
| ------------------------------ | ----- | ---------- | ------------ | ------------ |
| Single provider                | High  | Low        | Medium       | High         |
| Multi-provider via gateway     | Medium| High       | Medium       | Low          |
| Client-hosted (sensitive envs) | Low   | Medium     | High         | Low          |

**Owner:** Marcus | **Due:** 18 Feb 2026

### Decision 2: Evidence Vault System

| Option                        | Speed | Auditability | Scale Cost |
| ----------------------------- | ----- | ------------ | ---------- |
| Templates in repo + Drive     | Fast  | Low          | Low        |
| Lightweight web app (MVP)     | Medium| Medium       | Medium     |
| Dedicated GRC tool            | Slow  | High         | High       |

**Owner:** Don | **Due:** 22 Feb 2026

### Decision 3: Security Baseline for LLM Apps

| Option                                  | Regulated-Client Ready | Delivery Overhead |
| --------------------------------------- | ---------------------- | ----------------- |
| Minimum viable (injection defenses, approvals) | Partial          | Low               |
| Full security program (SIEM, DLP, SSO)  | Yes                    | High              |

**Owner:** Willem | **Due:** 22 Feb 2026

---

## 9. Risks and Mitigations

| Risk                                            | Mitigation                                                                  |
| ----------------------------------------------- | --------------------------------------------------------------------------- |
| AIPLAN looks like "just another AI consulting"  | Lead with scorecard baseline, evidence log, and eval harness. Make tangible.|
| Over-automation without guardrails              | Approvals for high-impact actions, least-privilege tools, action logs.       |
| Measurement theater                             | Baseline-first, defined KPIs, quarterly snapshots.                          |
| Platform overbuild                              | Ship services engine first; build software only to remove repeated pain.    |

---

## 10. Actions

| Action                                                        | Owner  | Support | Due         | Acceptance Test                                                  |
| ------------------------------------------------------------- | ------ | ------- | ----------- | ---------------------------------------------------------------- |
| Build VirtuGrow AIPLAN GTM templates (3 offers)               | Willem | Hans    | 22 Feb 2026 | Three funnels working end-to-end including booking and follow-up |
| Publish Governance-in-a-Box v1 (templates + instructions)     | Marcus | Don     | 22 Feb 2026 | Templates exist in repo and a sample client pack is filled       |
| Stand up Evidence Log + Export SOP (monthly)                  | Don    | Willem  | 28 Feb 2026 | Evidence log template used on one pilot, export tested           |
| Implement Eval Harness v1 (tests + regression)                | Willem | Marcus  | 07 Mar 2026 | Test suite runs and flags regressions for a sample use case      |
| Define Scorecard v1 (KPI catalog + rubric + snapshot process) | Marcus | Hans    | 07 Mar 2026 | KPI catalog exists, one snapshot completed on a pilot            |
| Create Sector Playbook v0.1 for 2 target sectors              | Hans   | Marcus  | 14 Mar 2026 | Two playbooks drafted with offers, ROI levers, and tooling map   |

---

## 11. KPIs and Measurement

| KPI                      | Unit              | Baseline | Target         | Cadence   | Data Source          | Owner  |
| ------------------------ | ----------------- | -------- | -------------- | --------- | -------------------- | ------ |
| Client AI Maturity Score | points (0–100)    | TBD      | +15 in 90 days | Quarterly | Scorecard snapshots  | Marcus |
| Time-to-first-value      | days              | TBD      | < 30           | Per project | Delivery tracker   | Willem |
| Evidence Coverage        | % controls mapped | TBD      | 90%            | Monthly   | Evidence log         | Don    |
| Lead-to-call conversion  | %                 | TBD      | +25%           | Weekly    | VirtuGrow dashboards | Willem |
| Proposal win rate        | %                 | TBD      | +15%           | Monthly   | CRM pipeline         | Marcus |

> **Note:** All baselines are TBD. Establishing baselines is a prerequisite for targets to be meaningful. The Scorecard v1 work (due 07 Mar 2026) must prioritize baseline capture.

---

## 12. Evidence Log

| Control/Requirement    | Evidence Artifact           | Location                     | Owner  | Status  | Last Updated |
| ---------------------- | --------------------------- | ---------------------------- | ------ | ------- | ------------ |
| AI governance baseline | Governance-in-a-Box pack v1 | `docs/governance/`           | Don    | Planned | 08 Feb 2026  |
| Evaluation practice    | Eval Harness v1 test suite  | `products/evaluation_harness/` | Willem | Planned | 08 Feb 2026  |
| Scorecard methodology  | KPI catalog + rubric        | `products/scorecard/`        | Marcus | Planned | 08 Feb 2026  |
| GTM funnels live       | VirtuGrow AIPLAN templates  | VirtuGrow workspace          | Hans   | Planned | 08 Feb 2026  |

---

## 13. Appendix

### A. Minimal Tooling Checklist

- [ ] VirtuGrow workspace template and funnels
- [ ] Project tracker template
- [ ] Governance templates pack
- [ ] Evidence log and export SOP
- [ ] Eval harness and test suites
- [ ] Scorecard rubric and snapshot procedure

### B. Naming and Versioning Convention

```
AIPLAN/<Area>/<Artifact>/<Client|Internal>/<YYYY-MM-DD>_vX.Y
```

Semantic versioning: `MAJOR.MINOR.PATCH`

### C. Change Log

| Version | Date        | Changes                                                                                         |
| ------- | ----------- | ----------------------------------------------------------------------------------------------- |
| 1.0     | 08 Feb 2026 | Initial dossier — AI tooling stack, VirtuGrow coverage, gaps, rollout plan, and phased roadmap. |
