# USE_LOG.md

**Continuous-Use Ledger for the Xmmersia™ Mark**

This file is the dated, public record of Xmmersia™ in commercial use. Each entry is a discrete, verifiable event — a commit, a deployment, a milestone, an institutional adoption. Entries are dated and appended in chronological order. New entries are added as the ecosystem continues in use; entries are never removed or backdated.

The purpose of this log is to establish, on the public record, the continuous and expanding use of the Xmmersia™ mark in commerce since 2025.

**Owner:** Marc Santugini
**Repository:** https://github.com/Ayahualulco/Xmmersia-LegalMate
**Live Portal:** https://xmmersia.com

---

## 2025

### 2025-04-30 — Earliest internal use
First documented internal use of the Xmmersia name during ecosystem planning. (Earlier dated artifacts, if recovered, may be added retroactively as long as they are independently verifiable.)

### 2025-07 — First public Xmmersia repositories
The Ayahualulco GitHub organization publishes the first set of Xmmersia-named repositories. The "Mate" and "Sentinel" agent taxonomy is established as Xmmersia ecosystem terminology.

### 2025-12-23 — Portal frontend deployed to xmmersia.com — first-use date for online use
The Training Hub frontend is deployed to production at xmmersia.com, hosted on Vercel with custom domain configured through Squarespace DNS. The site goes live in "Coming January 2026" pre-launch mode, displaying the Xmmersia™ mark publicly for the first time. **This date establishes the priority date of first use of the Xmmersia™ mark for online services.**

### 2025-12-25 — Le Veilleur v1.0.0 deployed
First Xmmersia agent deployed to production on Render. UVA Box OAuth 2.0 storage integration verified. A2A Protocol v0.2.5 endpoints live.

---

## 2026

### 2026-01-01 — LegalMate repository launched
Public repository `Xmmersia-LegalMate` published on GitHub. Original `XMMERSIA_TRADEMARK_EVIDENCE_SIGNED.pdf` committed as initial trademark evidence filing. First public common-law trademark documentation for the Xmmersia™ mark.

Commit: `9876ed3`
Repository: https://github.com/Ayahualulco/Xmmersia-LegalMate

### 2026-01-12 — Production launch for ECON 3010 (Spring 2026)
Xmmersia™ Training Hub goes live for 81 students enrolled in the ECON 3010 course (Intermediate Microeconomics) at the University of Virginia. Four Mates in production: Gaston, Lumière, Le Marteau, Le Veilleur. Student data stored in UVA Box under FERPA-compliant access. **First commercial use of the Xmmersia™ mark in service of paying-tuition students.**

### 2026-01 to 2026-02 — Hub expansion
The Portal expands from one user-facing hub at launch to multiple hubs serving differentiated user roles. Le Bilan (progress reports), Le Dashboard (director command center), and Le Laboratoire (assessment processing) come online.

### 2026-02-01 — First Master Status snapshot
The first Master Status document is published in L'Atelier (Portal v3.5.0 · 4 Hubs · 6 Agents). This begins the cumulative ecosystem-snapshot series.

### 2026-02-19 — Async task queue launches
Le Veilleur v4.0.0 ships with the async task queue (28 skills). Production-verified end-to-end. Establishes the analyst / memory / caller pattern that becomes the standard for long-running reasoning across the ecosystem.

### 2026-02-27 — Émile and Le Parcours launch
The Émile career advisor agent is deployed and the Le Parcours hub goes live. Career-development functionality joins the Xmmersia™ Portal.

### 2026-03-04 — ECO begins evaluating Diana / Themyscira
The Edwin T. Burton Economics Career Office (ECO) at the University of Virginia begins evaluating the Xmmersia™ ecosystem through the Themyscira hub and the Diana personal-assistant agent. ECO knowledge captured during this evaluation is stored in UVA Box under FERPA-compliant access at `Xmmersia/eco/`. **Marks the first third-party institutional adoption of the Xmmersia™ ecosystem beyond the original ECON 3010 deployment.**

### 2026-03-09 — Pipeline stabilization
Logs #340–359 — Lucie batch-grading pipeline stabilized; all admin commands operational.

### 2026-03-13 — Async grading and email notifications
Asynchronous grading pipeline plus student email notifications go live, completing the Lumière → Le Veilleur → student feedback loop.

### 2026-03-20 — Cost Minimization Quiz launch
Cost Minimization Quiz launches in the Training Hub. Master Status document for March 20, 2026 published.

### 2026-04-03 — Personal Assistant Architecture v1 published
Diana / Themyscira architecture documented in L'Atelier as the v1 personal-assistant pattern. Infrastructure & Compliance v1 also published — Box OAuth runbook, FERPA constraints, hosting topology.

### 2026-04-06 — Self-Hosting Migration plan published
Plan to migrate from Render to Hetzner VPS + Coolify documented in L'Atelier. (Plan; execution pending.)

### 2026-04-21 — Le Bilan async migration shipped
Le Bilan migrated to the async-task pattern. Both Le Bilan and Le Bureau briefings now run on the established analyst / memory / caller pipeline, end-to-end production-verified.

### 2026-04-23 — Personal Assistant Architecture v2 (Role abstraction)
PersonalAssistantRole library published as a public repository. Role abstraction enables any agent (starting with Gaston) to adopt the personal-assistant role without copying Diana's code. Establishes the AgentCore + RoleCore + HubCore three-layer architecture.

### 2026-04-25 — Master Status snapshot (Portal v7.5.5 · 7 Hubs · 7 Agents)
Five-week ecosystem update published in L'Atelier. Repository Inventory v1 published — canonical record of every active Xmmersia repository.

### 2026-04-28 — Interaction Memory Pipeline design v1
Design document for capturing instructor-student conversations for Gaston co-pilot training published in L'Atelier.

### 2026-04-28 — Le Préparateur public repository launched
Public Xmmersia repository `Xmmersia-LePreparateur` is created on GitHub. Adds a sixth public repository under the Xmmersia name to the ecosystem. Le Préparateur is a utility tool supporting the grading workflow.

### 2026-04-29 — LLM-Switchboard v1.0.0 design and code published
Public design document for LLM-Switchboard is filed in L'Atelier and v1.0.0 is committed to the public repository.

### 2026-04-30 — 2026 Q2 trademark evidence refresh
Continuous-use refresh deliverables committed to `Xmmersia-LegalMate`:
- `XMMERSIA_TRADEMARK_EVIDENCE_2026-04_SIGNED.pdf` — supplemental signed evidence covering January through April 2026
- `USE_LOG.md` — this file
- `trademark.md` — refreshed to reflect current ecosystem state
- `COMPLIANCE.md` — FERPA and data-handling posture documented
- `AUTHORSHIP.md` — human-AI authorship statement
- `README.md` — repository purpose clarified

Portal footer updated to display `© 2025-2026 Marc Santugini · Xmmersia™`.

### 2026-11-26 — COMPLIANCE.md hosting and repository-visibility corrections
Two clarifying corrections (the earlier entries above stay as written):
- **Hosting (finding #118).** The fleet moved from Render (agents) and Vercel (Portal) to a Hetzner VPS managed with Coolify on 2026-06-22, executing the 2026-04-06 plan above. `COMPLIANCE.md` sections 2.2, 4.3 and 5 now name Hetzner/Coolify for agents, Portal, operational logs and API-key environment variables; the log retention window is marked for confirmation. Document Date set to 2026-11-26.
- **Le Préparateur visibility (finding #119).** `Xmmersia-LePreparateur` is now a private repository, correcting the 2026-04-28 entry. The public Xmmersia repositories are AgentCore, HubCore, LegalMate, LLM-Switchboard and PersonalAssistantRole. `COMPLIANCE.md` section 6 and `trademark.md` section 2.2 updated to match.

### 2026-11-26 — COMPLIANCE.md section 4.3 retention line replaced
The confirmation placeholder in `COMPLIANCE.md` section 4.3 (added by the entry above) was replaced with: "Operational logs are Docker container logs on the Hetzner VPS, managed through Coolify. A fixed retention period is being set and this section will be updated when it is." No retention setting is recorded in the ecosystem's repositories yet; section 4.3 will be updated again when one is set. Document Date unchanged (2026-11-26).

---

## How New Entries Are Added

This log is updated when one of the following occurs:

1. **A new agent is deployed to production** under the Xmmersia™ ecosystem.
2. **A new hub is launched** in the Portal.
3. **A new institutional user adopts** any part of the ecosystem.
4. **A new public repository** bearing the Xmmersia name is created or made public.
5. **A new Master Status snapshot** is published in L'Atelier.
6. **A new trademark evidence document** is signed and committed.
7. **Any other public, dated, verifiable event** that demonstrates continuous use of the mark.

Each entry should include: the date (YYYY-MM-DD), a brief description of the event, and at least one verifiable reference (commit SHA, URL, version number, or repository path).

Entries are append-only. Past entries are not modified. Errors discovered after the fact are corrected by adding a clarifying entry, never by editing the original.

---

*© 2025–2026 Marc Santugini · Xmmersia™ is a common-law trademark of Marc Santugini.*
