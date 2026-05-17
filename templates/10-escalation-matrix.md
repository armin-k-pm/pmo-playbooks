# Escalation Matrix

> Who decides what, by when, and what triggers the next level. Removes the "should we escalate this?" debate.

**Project:** `[Project name]`
**Owner:** `[PMO / PM name]`
**Last reviewed:** `YYYY-MM-DD`

---

## Decision rights by issue category

| Issue category | L1 — Resolves at | L2 — Escalates to | L3 — Final authority | Time-to-escalate |
|---|---|---|---|---|
| **Daily operational issue** | Process Lead | PM | Sponsor | 24h if unresolved |
| **Scope change ≤ €5k or ≤ 5 days** | PM | Sponsor | SteerCo | 48h if blocked |
| **Scope change > €5k or > 5 days** | Sponsor | SteerCo | Programme Board | 5 business days |
| **Risk Score ≥ 15 (P×I)** | PM | Sponsor | SteerCo | Immediate |
| **Compliance / regulatory issue** | Compliance Lead | Sponsor + Legal | Programme Board | Same business day |
| **Vendor / supplier dispute** | PM | Procurement Lead | Sponsor | 48h |
| **Resource conflict** | PM + Resource Manager | Sponsor | SteerCo | 48h |
| **Data quality / reporting issue** | Data Lead | PM | Sponsor | 24h |

---

## Escalation triggers (the "what counts as escalating")

A situation must be escalated when **any** of these is true:

- Decision required exceeds the L1 owner's defined authority (see table above)
- Issue cannot be resolved within the time-to-escalate window
- Two consecutive missed deadlines on the same item
- Decision affects another workstream or external stakeholder
- Risk realisation appears probable (probability moves from 3 → 4+)
- Compliance, legal, regulatory or reputational dimension involved

---

## Escalation form (use in writing — keeps trail)

```
TO:        [L2 escalation owner]
FROM:      [L1 owner]
DATE:      YYYY-MM-DD
SUBJECT:   ESC-XXX — [Brief issue description]

1. What's happening
   [2 sentences]

2. Why it can't be resolved at L1
   [Authority? Time? Cross-team impact? Risk?]

3. Decision needed by
   [Specific date — be assertive]

4. Recommendation
   [Your suggested resolution + 1 sentence rationale]

5. Linked items
   RAID: R-XXX / I-XXX / D-XXX
   Action: AC-XXX
```

---

## Anti-patterns to avoid

- ❌ "Escalating for visibility" — escalation is for **decisions**, not for FYIs. Use the weekly status report for visibility.
- ❌ Skipping levels — if you go straight to the Sponsor when L2 should handle it, you undermine the structure.
- ❌ Verbal-only escalation — if it's not written, it didn't happen. Always confirm in email/ticket.
- ❌ Stockpiling — three small issues escalated together = noise. Escalate the first time the threshold is hit.

---

<sub>Template by Armin K · [pmo-playbooks](https://github.com/armin-k-pm/pmo-playbooks) · MIT</sub>
