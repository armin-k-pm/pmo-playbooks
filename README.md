# PMO Playbooks & Templates

A collection of project-management templates I keep coming back to. Plain Markdown — drop into any project repo, Notion page, Confluence space, whatever.

The rule I try to keep: if a template takes more than 5 minutes to update each week, it gets abandoned. So these are kept short. A few are slightly opinionated (the SteerCo agenda especially) — feel free to fork and disagree.

---

## Templates

### Core delivery (use weekly)

| # | Template | Use when… |
|---|---|---|
| 01 | [RAID Log](templates/01-raid-log.md) | One register for Risks, Assumptions, Issues, Decisions. Replaces 4 scattered docs. |
| 02 | [Weekly Status Report](templates/02-status-report.md) | Sponsor / SteerCo expects a one-pager that emphasises exceptions, not narrative. |
| 04 | [Action Tracker](templates/04-action-tracker.md) | Cross-team tasks slipping. Need owner + deadline visibility. |
| 07 | [Project Health Check](templates/07-project-health-check.md) | 5-question micro-assessment for a quick steering signal. |

### Decision-making

| # | Template | Use when… |
|---|---|---|
| 03 | [Decision Brief](templates/03-decision-brief.md) | A decision needs to be *made* — not endlessly discussed. One A4 page. |
| 09 | [Change Request (CR)](templates/09-change-request.md) | Scope change needs tracking + impact assessment + sign-off. |

### Governance & control

| # | Template | Use when… |
|---|---|---|
| 06 | [Risk Register (formal)](templates/06-risk-register.md) | Regulated / multi-vendor delivery. ISO 31000 alignment. |
| 10 | [Escalation Matrix](templates/10-escalation-matrix.md) | Removes the "should we escalate?" debate. Decision rights × time-to-escalate. |
| 11 | [SteerCo Agenda](templates/11-steerco-agenda.md) | Steering committee = decision meeting. Pre-read + structure + minutes format. |

### Stakeholder & launch

| # | Template | Use when… |
|---|---|---|
| 05 | [Stakeholder Map](templates/05-stakeholder-map.md) | Influence × Interest grid + engagement plan per quadrant. |
| 08 | [Go-Live Readiness Checklist](templates/08-go-live-checklist.md) | T-7 / T-0 / T+7 readiness check before any production switch. |

---

## How to use

```bash
git clone https://github.com/armin-k-pm/pmo-playbooks.git
cp pmo-playbooks/templates/01-raid-log.md  your-project/raid.md
# edit, commit to your own project repo
```

Or copy any template directly from the rendered Markdown on GitHub.

For `.xlsx` / `.docx` versions of any template (used in real SteerCo packs), see the companion repo **[pmo-dashboards](https://github.com/armin-k-pm/pmo-dashboards)**.

---

## Methodology references

PMBOK 7th Edition · PRINCE2 (AXELOS) · APM Body of Knowledge · ISO/IEC 21500 · ISO/IEC 31000 · operational lessons from regulated FinTech and EU marketplace delivery.

---

## License

[MIT](LICENSE) — fork, adapt, use commercially. Attribution appreciated but not required.

---

<sub>Part of [github.com/armin-k-pm](https://github.com/armin-k-pm) · Maintained by Armin K · PMP® · MSc Project Management</sub>
