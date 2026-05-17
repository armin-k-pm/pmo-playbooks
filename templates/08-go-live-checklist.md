# Go-Live Readiness Checklist

> Three windows: **T-7 days**, **T-0 (cut-over)**, **T+7 days (hypercare close-out)**.
> If any item is red at T-1, the go-live moves.

---

**Project:** `[Project name]`
**Go-live date:** `YYYY-MM-DD HH:MM CET`
**Cut-over owner:** `[Name]`
**Hypercare lead:** `[Name]`

---

## T-7 days — Readiness

| # | Item | Owner | Status |
|---|---|---|---|
| 1 | Scope frozen; no open change requests above S2 | PM | ☐ |
| 2 | UAT sign-off received from all process owners | Process leads | ☐ |
| 3 | Production environment provisioned + smoke-tested | Tech lead | ☐ |
| 4 | Data migration dry-run completed; deltas reconciled | Data lead | ☐ |
| 5 | Roll-back plan documented and rehearsed | Tech lead | ☐ |
| 6 | Support channels established (ticket queue, on-call rota) | Support lead | ☐ |
| 7 | Communications sent (internal + external where applicable) | Comms | ☐ |
| 8 | Compliance / legal sign-off documented | Compliance | ☐ |
| 9 | Training delivered + materials handed over | Training lead | ☐ |
| 10 | Sponsor decision: Go / No-go meeting scheduled | PM | ☐ |

---

## T-0 — Cut-over day

| # | Item | Owner | Status |
|---|---|---|---|
| 1 | Final go decision confirmed by Sponsor | Sponsor | ☐ |
| 2 | Cut-over window communicated 24h prior | Comms | ☐ |
| 3 | Cut-over team on standby (named contacts + rota) | PM | ☐ |
| 4 | Migration scripts executed in agreed sequence | Tech lead | ☐ |
| 5 | Smoke tests passed post-migration | QA lead | ☐ |
| 6 | First-hour monitoring confirmed stable | Support lead | ☐ |
| 7 | Go-live announcement sent | Comms | ☐ |
| 8 | RAID updated with day-0 observations | PMO | ☐ |

---

## T+7 days — Hypercare close-out

| # | Item | Owner | Status |
|---|---|---|---|
| 1 | All P1/P2 incidents from first 7 days resolved or with plan | Support lead | ☐ |
| 2 | Stakeholder feedback session held | PM | ☐ |
| 3 | Performance vs. baseline KPIs reviewed | Process leads | ☐ |
| 4 | Hypercare team handed over to BAU support | Support lead | ☐ |
| 5 | Lessons learned session held + documented | PMO | ☐ |
| 6 | Project formally closed (sponsor sign-off) | Sponsor + PMO | ☐ |
| 7 | Benefits realisation review scheduled (T+30 / T+90) | Sponsor | ☐ |

---

## Red-line rule

If any **bold-priority item** at T-1 day is not ✓, escalate to Sponsor for go/no-go re-decision. **Hope is not a plan.**

---

<sub>Template by Armin K · [pmo-playbooks](https://github.com/armin-k-pm/pmo-playbooks) · MIT</sub>
