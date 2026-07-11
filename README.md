# consortium-ai-case-study
<div align="center">

# Consortium AI

### Catch the trade-finance fraud your bank can't see alone.

**A privacy-preserving fraud-detection network for commercial banks —
confidence-gated AI screening, accountable human review, and cross-institution
signal matching where identities never leave the building.**

[**Live Product**](https://consortium-ai-web.vercel.app) ·
[**Interactive Demo** (no signup)](https://consortium-ai-web.vercel.app/demo) ·
[**Security Architecture**](https://consortium-ai-web.vercel.app/security)

`Next.js 15` · `Supabase` · `Postgres RLS` · `Gemini Flash` · `TypeScript` · `Turborepo`

</div>

> **Note on source availability:** the production codebase is proprietary
> (Copyright © 2026 Consortium AI, All Rights Reserved) and available for
> review under NDA for enterprise evaluation. This case study documents the
> problem, architecture, and verifiable security properties — everything a
> technical evaluator needs, with nothing a competitor can copy.

---

## 🎬 Two-Minute Walkthrough

<!-- PLACEHOLDER: embed 2-minute Loom demo. Suggested storyboard:
     0:00 landing page → 0:20 /demo gate playground (drag confidence below
     threshold, watch fail-safe routing) → 0:50 drop a real invoice PDF →
     1:10 auto-approval + anonymized hashes → 1:30 Signals page cross-node
     match with quality score → 1:50 audit trail with actor attribution. -->

[![Watch the demo](docs/media/loom-thumbnail.png)](https://www.loom.com/share/PLACEHOLDER)

---

## The Problem: Fraud Lives Between Banks

Duplicate financing and trade-based money laundering (TBML) exploit a
structural blind spot: **the same invoice, supplier, or shell counterparty
presented at five institutions, each seeing only its own slice.** No single
bank's controls can catch a pattern that only exists across banks — and banks
categorically cannot pool customer data to look for it.

Meanwhile, inside each bank, the workflow compounds the risk:

- Invoice data is re-keyed manually or extracted by AI tools that nobody
  governs *when the AI is wrong* — a mis-read amount slips straight through.
- Four-eyes approvals live in email threads; proving *who approved what,
  when* to an examiner is archaeology.
- "Have we seen this supplier before?" is answered by memory and luck.

## The Insight

Banks will never share customer data — **and they don't need to.** A SHA-256
hash of an invoice number matches across institutions without revealing the
invoice to anyone. Share *signals*, never *data*.

## The Architecture: A Point-to-Point Consortium of Sovereign Nodes

Each bank runs its own **node** — its own gate, its own reviewers, its own
data. Nodes exchange only anonymized signals, wired point-to-point with
mutually exchanged credentials. **There is no central data lake to breach.**

```mermaid
flowchart LR
    subgraph BankA ["🏦 Bank A — Sovereign Node"]
        A1[Invoice PDF / API] --> A2["AI Extraction<br/>(per-field confidence)"]
        A2 --> A3{"Fail-Safe<br/>Confidence Gate"}
        A3 -- "all fields ≥ threshold" --> A4["SHA-256<br/>Anonymization"]
        A3 -- "any doubt" --> A5["Human Review Queue<br/>(authenticated reviewers)"]
        A5 -- approved --> A4
        A4 --> A6[("Signal Store<br/>hashes only")]
    end

    subgraph BankB ["🏦 Bank B — Sovereign Node"]
        B6[("Signal Store")]
    end

    A6 <-. "anonymized signals only<br/>(bearer-keyed inbox, raw fields REJECTED)" .-> B6
    A6 --> A7["Signals: scored cross-node matches<br/>(strong / elevated / noted)"]

    style A3 fill:#1F6FEB,color:#fff
    style A4 fill:#238636,color:#fff
```

<!-- PLACEHOLDER: docs/media/architecture-full.png — high-fidelity system
     diagram (middleware gate → canonical route stack → RLS Postgres →
     consortium transport), exported from the design system. -->

### The pipeline, in one pass

| Stage | What happens | The property that matters |
|---|---|---|
| **1 · Extract** | PDF/photo/text → Gemini multimodal extraction with per-field confidence; or structured JSON via API | AI output is treated as **untrusted** — normalized, clamped, and re-gated like manual input. The model can never approve itself. |
| **2 · Gate** | Every critical field independently compared to the bank's own threshold | **Fail-safe by construction:** a missing confidence scores 0.0 and fails; a high overall score can never mask a failing field; corrupt config can never relax the gate. |
| **3 · Review** | Anything below threshold routes to registered, active reviewers | Reviewers linked to their own login are **authenticated identities** — not even the workspace owner can assert their decisions. |
| **4 · Anonymize** | Supplier, buyer, invoice number → SHA-256; amount/currency/date stay clear for risk scoring | Enforced *at the receiving API*: payloads containing raw identity fields are rejected (`400 raw_identity_rejected`) — a property outsiders can probe. |
| **5 · Match & Score** | Hash overlaps against the bank's **own** transactions only | Explainable match-quality scoring (invoice reuse weighted highest — the duplicate-financing fingerprint); every point carries a written reason an analyst can defend to a regulator. |
| **6 · Audit** | Every state change appended to an immutable trail | **Actor-attributed:** each event names the human, the authenticated reviewer, or the API key that caused it. One-click CSV for the exam pack. |

---

## 📸 Product

<!-- PLACEHOLDER GALLERY — high-fidelity screenshots (dark theme, IBM Plex):
  docs/media/01-dashboard.png     — Banker's workstation: review counter, consortium alerts, activity chart
  docs/media/02-demo-gate.png     — Public /demo: the real gate failing safe in-browser
  docs/media/03-signals.png       — Scored cross-node match cards with "Why this score"
  docs/media/04-audit.png         — Actor-attributed audit trail (by email / by api-key)
  docs/media/05-playground.png    — In-app API playground: live request console + cURL builder
  docs/media/06-partners.png      — Node-to-node onboarding
-->

| The Banker's Workstation | Scored Consortium Signals |
|---|---|
| ![Dashboard](docs/media/01-dashboard.png) | ![Signals](docs/media/03-signals.png) |

| The Fail-Safe Gate (public demo) | Immutable Actor-Attributed Audit |
|---|---|
| ![Demo](docs/media/02-demo-gate.png) | ![Audit](docs/media/04-audit.png) |

**Don't take the screenshots' word for it** — the [interactive demo](https://consortium-ai-web.vercel.app/demo)
runs the *actual production gate function* and real SHA-256 hashing in your
browser, no signup, nothing stored.

---

## Security Model: Properties, Not Promises

The differentiator is that the security claims are **enforced in code and
verifiable from outside**:

- 🔒 **Zero-data-exposure matching** — identities cross the node boundary
  only as SHA-256 hashes. Verified end-to-end: hashes recomputed from a real
  source invoice PDF match the stored signals bit-for-bit.
- 🚫 **Enforcement at the boundary** — POST a raw `supplier_identity` to the
  consortium inbox and it answers `400 raw_identity_rejected`. Try it.
- 🏛️ **Accountable multi-tenancy** — Postgres row-level security isolates
  every workspace at the database layer; roles (viewer < analyst < admin)
  are rank-based and server-verified; stored junk coerces *down*, never up.
- 📜 **Immutable actor-attributed auditing** — the trail is append-only,
  written only by the server, and names its actor on every event.
- 🛡️ **Defense in depth** — middleware page-gate *plus* per-route session
  re-verification; strict CSP (`frame-ancestors 'none'`); show-once API-key
  secrets stored only as hashes; prompt-injection guards in both directions
  around the LLM.
- ⚖️ **Compliance never scales down** — pricing tiers scale capacity and
  team size; the gate, anonymization, and audit rules are identical on every
  tier by design.

## Engineering Discipline

| Signal | Value |
|---|---|
| Automated tests | **70** (web product) + **137** (Python reference node) |
| Compliance invariants under test | Gate fail-safety, anonymization boundary, role/tier coercion, CSV-injection neutralization |
| Migrations | 6, additive-only, defensive-read pattern (code ships before SQL, nothing breaks in between) |
| Design system | Token-governed (`DESIGN.md`, lint-clean), IBM Plex, WCAG AA |
| Verification bar | `type-check` + `test` + `build` green before every push, plus post-deploy production probes |

## Tech Stack

**Next.js 15** (App Router, server components) · **Supabase** (auth +
**Postgres with row-level security**) · **Gemini Flash** (multimodal
extraction behind a provider-resilience layer: retirement-proof model alias,
backoff, capacity failover) · **TypeScript** end-to-end · **Turborepo**
monorepo · **Tailwind** on a single token system · **Vitest** / **pytest**.

---

## Evaluate It

- **Prospects / pilots:** [live demo](https://consortium-ai-web.vercel.app/demo) →
  then email **abuahmad105116@gmail.com** (subject `PILOT`) for a guided
  walkthrough and design-partner terms.
- **Security teams:** start at [/security](https://consortium-ai-web.vercel.app/security),
  then probe the public boundary behaviors described above.
- **Source review:** available under NDA — subject `LICENSING`.

<div align="center">
<sub>Copyright © 2026 Consortium AI. All rights reserved. This document may be
shared freely; the software it describes may not.</sub>
</div>
