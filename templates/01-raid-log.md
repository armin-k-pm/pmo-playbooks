# RAID Log

> One register for **R**isks, **A**ssumptions, **I**ssues and **D**ecisions.
> Updated weekly. Reviewed in the Monday status meeting. Escalated only when threshold is breached.

**Project:** `[Project name]`
**Owner:** `[PMO / PM name]`
**Last updated:** `YYYY-MM-DD`
**Review cadence:** Weekly · Mondays · 15 min

---

## R — Risks (events that may happen)

| ID | Date raised | Risk description | Category | Probability (1–5) | Impact (1–5) | Score | Owner | Mitigation | Status | Next review |
|---|---|---|---|---|---|---|---|---|---|---|
| R-001 | 2026-05-12 | Vendor X cannot deliver hardware before W34 | Supply | 4 | 5 | 20 | Armin K | Source from secondary vendor; pre-buy buffer stock | Open | W22 |
| R-002 | 2026-05-14 | GPSR producer info missing on 3 SKUs | Compliance | 3 | 4 | 12 | Compliance Lead | Update listing copy; verify LUCID number | Mitigating | W21 |

**Escalation rule:** Score ≥ 15 (P×I) → escalate to Sponsor within 48h.

---

## A — Assumptions (we believe true, not verified)

| ID | Description | Verified by | Verified date | Status |
|---|---|---|---|---|
| A-001 | API rate limit will not be hit at scale | Tech Lead | _pending_ | Open |
| A-002 | Q3 budget reallocation approved by SteerCo | Sponsor | 2026-05-08 | Confirmed |

**Rule:** Every assumption must have an owner + verification date or it becomes a risk.

---

## I — Issues (things that have already happened)

| ID | Date raised | Issue | Impact | Owner | Resolution | Status | Closed date |
|---|---|---|---|---|---|---|---|
| I-001 | 2026-05-10 | Production data export missing W18 | Reporting delayed 5 days | Data Lead | Manual export until pipeline fixed | In progress | — |

---

## D — Decisions (recorded for traceability)

| ID | Date | Decision | Made by | Rationale | Affects | Reversible? |
|---|---|---|---|---|---|---|
| D-001 | 2026-05-08 | Proceed with phased go-live (DE → AT → CH) | Sponsor + SteerCo | Reduces operational risk; aligns with hiring plan | Workstreams 2, 4 | Y — single market revertable |
| D-002 | 2026-05-13 | Adopt RAID weekly cadence | PMO | Replaces 4 scattered docs | All teams | Y |

---

## How to use this template

1. **Don't** treat it as a wall of red. Score honestly; over-rating impact dilutes signal.
2. Each row needs an **owner** — not "team" or "function".
3. **Closed** items move to an archive section (or separate `raid-archive.md`) — don't delete.
4. Review takes 15 minutes. If it takes longer, the log is too detailed.
5. Sponsor sees only items at Score ≥ 12 in the weekly status report.

---

<sub>Template by Armin K · [pmo-playbooks](https://github.com/armin-k-pm/pmo-playbooks) · MIT</sub>
