# XMMERSIA™ — Trademark Evidence

## Continuous and Expanding Use — January 2026 to April 2026

**Document Date:** April 30, 2026
**Document Type:** Common-Law Trademark Evidence — 2026 Q2 Update
**Owner:** Marc Santugini
**Brand:** Xmmersia™
**Domain:** xmmersia.com
**Repository (Public):** https://github.com/Ayahualulco/Xmmersia-LegalMate
**Supersedes:** Nothing. Supplements `XMMERSIA_TRADEMARK_EVIDENCE_SIGNED.pdf` (2026-01-01).

---

## 1. Purpose of This Document

This document supplements the original Xmmersia trademark evidence filing dated January 1, 2026. It establishes **continuous, expanding, and verifiable commercial use of the Xmmersia™ mark** through April 30, 2026, building on the public online use of the mark at xmmersia.com beginning December 23, 2025 and the in-classroom commercial use beginning January 12, 2026.

Common-law trademark rights in the United States arise from actual use of a mark in commerce. Those rights are strengthened by (a) public, dated evidence of use, (b) demonstrable expansion of use over time, and (c) third-party adoption of the mark within real institutional contexts.

This document establishes all three.

---

## 2. Summary of Continuous Use (December 2025 – April 2026)

The Xmmersia™ ecosystem has been in **continuous public use** at https://xmmersia.com since December 23, 2025, when the Portal frontend went live in pre-launch mode displaying the Xmmersia™ mark. **Continuous live production with paying student users** began on January 12, 2026, the launch date of the Training Hub for the Spring 2026 semester at the University of Virginia.

In the period covered by this document, the ecosystem has substantially expanded:

- **Users:** 81 students enrolled in the ECON 3010 course at the University of Virginia have used the Training Hub continuously since the January 12, 2026 launch.
- **Third-party adoption:** The University of Virginia's Edwin T. Burton Economics Career Office (the "ECO") began evaluating the Xmmersia ecosystem on March 4, 2026 through the Themyscira hub and the Diana personal-assistant agent. Use is ongoing as of the date of this document.
- **Hubs:** The Portal expanded from one user-facing hub at launch to **eight distinct hubs** (Le Dashboard, Le Laboratoire, L'Atelier, Le Bureau des TAs, Training Hub, Le Bilan, Le Parcours, Themyscira).
- **Agents:** The deployed agent roster expanded from four agents at launch (Gaston, Lumière, Le Marteau, Le Veilleur) to **seven deployed agents** (adding Lucie, Émile, Diana), with one additional agent in development (OL-E).
- **Repositories:** The Xmmersia GitHub organization (`Ayahualulco`) maintains 22 active repositories, of which 6 are public and 16 are private. Each repository carries the Xmmersia name in its repository identifier.

All of the above is verifiable through public sources: the live Portal at xmmersia.com, the public GitHub commit history, and publicly viewable repositories under the Ayahualulco organization.

---

## 3. The Xmmersia™ Ecosystem as of April 30, 2026

### 3.1 The Portal (xmmersia.com)

**Portal version:** v8.0.0
**Deployment:** Vercel (production)
**Domain:** xmmersia.com (custom domain via Squarespace DNS)
**Authentication:** Magic-link email auth, role-based access control (director, ta, eco, student)
**First public deployment:** December 23, 2025 ("Coming January 2026" pre-launch mode)
**Production launch:** January 12, 2026

The Portal is the user-facing surface of the Xmmersia™ ecosystem and bears the Xmmersia™ mark prominently throughout.

### 3.2 The Eight Hubs

Each hub is a named section of the Portal serving a specific user role and purpose:

| Hub | Access | Purpose |
|-----|--------|---------|
| Le Dashboard | Director only | Command center — agent communication, system overview |
| Le Laboratoire | Director only | Assessment processing via Lucie batch pipeline |
| L'Atelier | Director only | Versioned design documents and build guides |
| Le Bureau des TAs | Teaching assistants + Director | AI briefings for 1:1 student meeting prep |
| Training Hub | All users | Practice worksheets, AI grading, Budget Quiz |
| Le Bilan | All users | Progress reports, AI briefing, chat with Gaston |
| Le Parcours | All users | Career hub — PACE activities + Émile coaching |
| Themyscira | ECO + Director | Personal-assistant workspace — Diana |

### 3.3 The Seven Deployed Agents

All agents are deployed on Render and communicate via the A2A Protocol v0.2.5. Each agent name is a distinctive component of the Xmmersia™ ecosystem.

| Agent | Version | Role | Function |
|-------|---------|------|----------|
| Gaston | v3.1.2 | Conductor | User-facing tutor and orchestrator |
| Lumière | v6.10.0 | Specialist | AI grader with dual-OCR pipeline |
| Le Marteau | v4.1.0 | Specialist | Practice problem generator |
| Le Veilleur | v5.0.0+ | Specialist | Storage, tracking, task queue, native booking |
| Lucie | v2.0.1 | Specialist | Batch assessment processing |
| Émile | v1.2.0 | Specialist | Career advisor — PACE + vision AI |
| Diana | v1.3.1 | Personal Assistant | ECO Director assistant in Themyscira |

### 3.4 Agent in Development

| Agent | Version | Status |
|-------|---------|--------|
| OL-E | v0.1.0 | In development — vision-first board reading agent for the physical/immersive frontier |

### 3.5 Foundation Components

| Component | Purpose | Visibility |
|-----------|---------|------------|
| Xmmersia-Portal | Flask application — xmmersia.com | Private |
| Xmmersia-AgentCore | BaseAgent / BaseSkill foundation for all agents | Public |
| Xmmersia-A2AProtocol | A2A Protocol v0.2.5 wrapper | Private |
| Xmmersia-HubCore | Auth, consent, and configuration patterns | Public |
| Xmmersia-Core | Shared library (image preparation, page extraction) | Private |
| Xmmersia-LegalMate | This repository — trademark and compliance evidence | Public |
| Xmmersia-DevMate | Templates and schemas for institutional memory | Private |
| Xmmersia-LLM-Switchboard | LLM provider abstraction layer | Public |
| Xmmersia-PersonalAssistantRole | Reusable role definition for personal assistant agents | Public |
| Xmmersia-LePreparateur | Repository preparation utility | Public |

---

## 4. Documented Use in Commerce

### 4.1 University of Virginia — ECON 3010 Spring 2026

Since January 12, 2026, the Xmmersia™ Training Hub has served students enrolled in the ECON 3010 course (Intermediate Microeconomics) at the University of Virginia. The deployment has been continuous through the Spring 2026 semester. Student data is stored in University of Virginia Box (UVA Box) under FERPA-compliant access controls, accessed by the Le Veilleur agent via OAuth 2.0.

**Storage path:** `Xmmersia/TrainingHub/Econ3010/26Sp/`

### 4.2 University of Virginia — Edwin T. Burton Economics Career Office (ECO)

Beginning March 4, 2026, the Edwin T. Burton Economics Career Office at the University of Virginia began evaluating the Xmmersia™ ecosystem through the Themyscira hub and the Diana personal-assistant agent. Knowledge captured during this evaluation is stored in University of Virginia Box (UVA Box) under FERPA-compliant access controls.

**Storage path:** `Xmmersia/eco/`

### 4.3 Public Surfaces Bearing the Mark

The Xmmersia™ mark is displayed on every page of the Portal at xmmersia.com, in every public repository description under the Ayahualulco GitHub organization, and in this `LegalMate` repository. Public-facing pages on xmmersia.com display the mark along with the agent names and hub names listed above.

---

## 5. Intellectual Property Posture

### 5.1 University of Virginia Policy

The University of Virginia's intellectual property policy (RES-001) does not claim ownership of work produced under the conditions documented in the original 2026-01-01 evidence filing. The conditions confirmed in that filing remain unchanged as of this document's date:

- The Xmmersia ecosystem is developed by Marc Santugini.
- AI subscriptions (Claude, OpenAI, Gemini, Mistral) used during development are paid for using discretionary research funds, which qualify as "incidental supplies" rather than "significant university resources" under RES-001.
- The University of Virginia has not asserted any ownership claim over Xmmersia™.

### 5.2 Author and Owner

Marc Santugini is the sole author and owner of the Xmmersia™ mark, the Xmmersia™ ecosystem, and all associated intellectual property. AI systems used in development are tools; the work-as-a-whole, including all design decisions, integration, naming, branding, and architectural choices, is human-authored by Marc Santugini.

### 5.3 License Posture

The `Xmmersia-LegalMate` repository is licensed under the MIT License. Public companion repositories carry their own license files. The Xmmersia™ word mark, the agent names, and the hub names are claimed as common-law trademarks of Marc Santugini and are not licensed under MIT or any other open-source license. **The MIT license applies to the code; the marks remain proprietary.**

---

## 6. Verifiable Evidence

The following public artifacts independently corroborate the claims in this document:

| Evidence Type | Location | Verifiability |
|---------------|----------|----------------|
| Original signed evidence | `XMMERSIA_TRADEMARK_EVIDENCE_SIGNED.pdf` (this repo, 2026-01-01) | GitHub commit history |
| Live Portal | https://xmmersia.com | Anyone can visit |
| Public repositories | https://github.com/Ayahualulco | Public commit history with timestamps |
| LegalMate repository | https://github.com/Ayahualulco/Xmmersia-LegalMate | Public, MIT-licensed |
| Continuous-use log | `USE_LOG.md` (this repo) | Updated alongside this document |
| Trademark guide | `trademark.md` (this repo) | Updated alongside this document |
| Visual evidence | `evidence/` folder (this repo) | Dated screenshots and assets |

---

## 7. Declaration

I, Marc Santugini, declare under my own signature that:

1. I am the sole human author and owner of the Xmmersia™ mark and the Xmmersia™ ecosystem.
2. The facts stated in this document are true and accurate to the best of my knowledge as of the document date.
3. The Xmmersia™ mark has been in continuous and expanding commercial use from at least December 23, 2025 (online public use of the mark at xmmersia.com) and January 12, 2026 (in-classroom commercial use), through the date of this document.
4. This document, together with the prior `XMMERSIA_TRADEMARK_EVIDENCE_SIGNED.pdf` filing of January 1, 2026, constitutes my common-law trademark evidence record for the Xmmersia™ mark.

**Signed:** _______________________________

**Name:** Marc Santugini

**Date:** _______________________________

**Location:** Charlottesville, Virginia, United States

---

*This document is published in the public `Xmmersia-LegalMate` repository at https://github.com/Ayahualulco/Xmmersia-LegalMate and is timestamped by GitHub commit history. © 2025–2026 Marc Santugini · Xmmersia™ is a common-law trademark of Marc Santugini.*
