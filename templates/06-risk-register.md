# Risk Register (Formal)

> Heavier than RAID. Use for regulated environments, multi-vendor delivery, or anything with a SteerCo / audit trail requirement.

**Project:** `[Project name]`
**Risk owner:** `[Name]`
**Methodology:** ISO/IEC 31000 · PMI Practice Standard for Project Risk Management
**Review cadence:** Bi-weekly with risk owner · Monthly with SteerCo

---

## Risk scoring scale

**Probability (1–5):** 1 Rare · 2 Unlikely · 3 Possible · 4 Likely · 5 Almost certain
**Impact (1–5):** 1 Negligible · 2 Minor · 3 Moderate · 4 Major · 5 Severe
**Score = P × I.** Action thresholds: Score ≥ 15 → escalate to Sponsor; Score ≥ 20 → SteerCo decision required.

---

## Risk register

| ID | Date raised | Risk description | Category | P | I | Score | Owner | Mitigation strategy | Contingency | Status | Next review |
|---|---|---|---|---|---|---|---|---|---|---|---|
| RR-001 | 2026-05-12 | Vendor X cannot deliver hardware before W34 | Supply | 4 | 5 | 20 | Armin K | Source from secondary vendor; pre-buy buffer | Slip M4 by 2 weeks | Active mitigation | W22 |
| RR-002 | 2026-05-14 | GPSR producer info missing on 3 SKUs | Compliance | 3 | 4 | 12 | Compliance | Update listing copy; verify LUCID | Pause listing | Mitigating | W21 |
| RR-003 | 2026-05-13 | Key process owner on leave during go-live | Resource | 3 | 3 | 9 | PM | Identify deputy; cross-train | Reschedule cut-over | Monitor | W23 |

**Categories used:** Supply · Compliance · Resource · Technical · Financial · Reputation · Stakeholder · Regulatory

---

## Risk treatment options

For each risk, treatment is one of:

- **Avoid** — change scope / approach to remove the risk entirely.
- **Mitigate** — reduce probability or impact.
- **Transfer** — insurance, contractual transfer to third party.
- **Accept** — knowingly tolerate; document and monitor.

---

## Escalation path

```
Risk owner  →  PM / PMO  →  Sponsor  →  SteerCo  →  Executive
   ≤ Score 11   Score 12-14   Score 15-19   Score ≥ 20    (regulator if applicable)
```

---

<sub>Template by Armin K · [pmo-playbooks](https://github.com/armin-k-pm/pmo-playbooks) · MIT</sub>
