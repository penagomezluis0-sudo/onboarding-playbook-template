# onboarding-playbook-template

Markdown-based client onboarding playbook template for SaaS delivery teams.

## Overview

`onboarding-playbook-template` is a structured, reusable onboarding framework designed for Service Delivery Managers and Customer Success teams. It covers the full onboarding lifecycle — from kickoff to go-live — with clear milestones, ownership assignments, and success criteria built in.

Built after running 10+ enterprise onboardings and realizing every team was reinventing the same documents from scratch each time.

## What's Included

```
onboarding-playbook-template/
├── 01-kickoff/
│   ├── kickoff-agenda.md
│   ├── stakeholder-map.md
│   └── discovery-questionnaire.md
├── 02-milestones/
│   ├── milestone-tracker.md
│   └── timeline-template.md
├── 03-escalation/
│   └── escalation-matrix.md
├── 04-success-criteria/
│   └── success-criteria-definition.md
├── 05-go-live/
│   └── go-live-checklist.md
└── README.md
```

## Features

- 📋 Ready-to-use kickoff agenda and discovery questionnaire
- 🗓 Milestone tracker with owner and due date columns
- 🚨 Escalation matrix template (L1 / L2 / L3)
- ✅ Go-live checklist with sign-off fields
- 🎯 Success criteria definition framework tied to client goals
- 🔁 Fully reusable — duplicate and adapt per client

## How to Use

1. Clone or download this repo
2. Duplicate the folder for each new client
3. Fill in client-specific details in each section
4. Share relevant sections with the client via PDF or Confluence

```bash
git clone https://github.com/penagomezluis0-sudo/onboarding-playbook-template.git
cd onboarding-playbook-template
```

## Sample — Escalation Matrix

| Level | Trigger | Owner | Response Time | Escalation Path |
|---|---|---|---|---|
| L1 | General questions / minor issues | Support Engineer | 4 hours | → L2 if unresolved in 8h |
| L2 | SLA at risk / configuration issues | SDM | 2 hours | → L3 if unresolved in 4h |
| L3 | Critical outage / data integrity | Delivery Director | 30 minutes | → Executive sponsor |

## Sample — Success Criteria Definition

| Objective | Metric | Target | Measurement Method | Review Date |
|---|---|---|---|---|
| System adoption | % of licensed users active | ≥ 80% | Product analytics | 30 days post go-live |
| SLA compliance | % tickets resolved within SLA | ≥ 95% | Jira reports | Monthly |
| Client satisfaction | CSAT score | ≥ 4.2 / 5 | Post-ticket survey | Quarterly |

## Roadmap

- [ ] Notion version of the playbook
- [ ] Confluence page export template
- [ ] Auto-populate client name via script

## License

MIT
