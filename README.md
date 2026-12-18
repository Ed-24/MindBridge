# MindBridge

**A community-based, digitally-coordinated mental health access system for Uganda.**

By Edith Musasizi · Proof of concept submitted 24 June 2026 · Status: pre-development

> MindBridge coordinates care. It does not diagnose or treat anyone itself. Anyone in danger is escalated to a crisis line and a facility, and no one should rely on the software alone in an emergency.

## The problem

About one in four Ugandans lives with a mental health condition, yet fewer than one in ten who need care receive it. There are only a few dozen psychiatrists, mostly in the capital, and mental health gets under 1% of the health budget. Affordable options already exist (peer support, lay-counsellor talk-therapy, guided self-help, group therapy, helplines), but they run in isolation. Nothing connects a person to the right one, checks the helper is qualified, escalates safely, follows up, or records outcomes.

## What MindBridge does

MindBridge is the coordinating layer, not another standalone service.

1. **One front door.** A person reaches it by app, SMS, USSD phone menu or voice (IVR), in their own language.
2. **Screen once.** A short scored screening runs, with a crisis check on every entry.
3. **Route to the right level of care.**

| Signal | Route |
|---|---|
| Crisis flags (self-harm intent, danger, psychosis) | Immediate escalation: crisis line plus fast-tracked facility referral |
| High score, severe or complex | Clinician or facility referral, tracked as a closed loop |
| Moderate score, common condition | Credentialed community supporter (including the "community bench") |
| Low score, mild or situational distress | Guided self-help with a scheduled check-back |
| Below threshold but seeking help | Information, signposting, optional self-help |

4. **Match** the person to a qualified, available supporter nearby by language, location, gender and issue type.
5. **Close the loop.** A referral is complete only when the receiving facility confirms the person was seen.
6. **Credential and supervise** the community workforce: apply and self-screen, train, assess competency, certify by tier, then ongoing supervision.
7. **Report.** Role-based dashboards, and summary indicators (never identifiable records) pushed to DHIS2, the national health information system.

## Users

Clients (especially young people, rural and post-conflict communities, refugees), community supporters (peer supporters, lay counsellors, village health team members, group facilitators), supervising professionals, facility staff, and district / Ministry planners.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Angular 17+ progressive web app (service workers, IndexedDB), TypeScript |
| Backend | Spring Boot 3.2+, Java 21, token-based security |
| Database | PostgreSQL 16 |
| Phone channels | SMS / USSD / IVR through a provider API (e.g. Africa's Talking) |
| Integration | DHIS2 Web API (tracker / ADX) |
| Infrastructure | Docker, Linux, regional or on-premise hosting |

## Pilot goals (18 months, 2–3 sub-counties)

- Connect at least 3,000 people to an appropriate level of support
- At least 70% of higher-level referrals verified complete
- Screen at least 5,000 people across all channels
- Credential at least 60 community supporters, all supervised
- First supported contact in under 7 days on average
- Clinically meaningful score drop in at least 60% of clients who finish a pathway
- Monthly data flow into DHIS2; works offline without losing records

## Documentation

- [docs/PRD.md](docs/PRD.md): product requirements, users, scope, risks
- [docs/TECHNICAL_DESIGN.md](docs/TECHNICAL_DESIGN.md): architecture, modules, data model, security
- The original proof of concept document is the source of truth. Items marked *proposed* in these docs are not in it and need a team decision.

## Repository layout (proposed)

```
MindBridge/
├── frontend/   # Angular PWA
├── backend/    # Spring Boot API
├── docs/
└── docker-compose.yml
```

## Getting started

Not applicable yet. Add setup steps once the code exists.

## Security note

This system handles highly sensitive health data. Never commit real data, credentials or API keys. Follow Uganda's Data Protection and Privacy Act, 2019.

## Author

Created by Edith Musasizi ([@Ed-24](https://github.com/Ed-24)).
