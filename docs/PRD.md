# MindBridge: Product Requirements Document

Version 0.2 · Draft · Based on Edith Musasizi's proof of concept (24/06/2026)

Items marked **(proposed)** are not in the proof of concept and need a team decision.

## 1. Problem

Uganda's mental health crisis is usually told as a shortage of specialists, but that is half the story. Affordable, proven options already exist (peer support, lay-counsellor talk-therapy, guided self-help, group therapy, crisis lines), yet they are scattered and invisible to planners. The binding constraint is the lack of a system that coordinates them: helps a person find the right one, confirms the helper is qualified, escalates safely, follows up and records it all.

Key facts: about 1 in 4 people affected; fewer than 1 in 10 treated; roughly one psychiatrist per million people; under 1% of the health budget (WHO benchmark 5%); more than 60% first seek help from traditional or faith healers; attempted suicide is still a criminal offence, which deters help-seeking.

## 2. Vision

A nationally owned mental health access system where community-based care is the default first line and specialists are reserved for cases that truly need them. MindBridge amplifies the wider response (training, specialist care, legal reform, financing) that government must lead. It does not replace it.

## 3. Users and stakeholders

| User | Need | What MindBridge gives them |
|---|---|---|
| Person seeking help | Nearby, affordable, stigma-free help in their language on any phone | One front door, routed to a fitting pathway, never a dead end |
| Community supporters | Training, recognition, stipend, supervision, manageable caseloads | Credentialing, matching, capped caseloads, escalation backup |
| Supervisors / clinicians | Spend scarce time only on cases that need them | Triage filtering, supervision dashboard, closed-loop referrals |
| Facilities | Manageable, trackable referrals | Verified referrals with feedback |
| District teams / Ministry | Reliable data, value for money | Indicators in DHIS2 |
| Families, schools, faith and traditional healers | A clear role and somewhere to send people | Enrolment as detection-and-referral nodes |

Priority groups: young people, rural and post-conflict communities (especially the north), refugees, and people with long-term conditions such as HIV.

## 4. Goals

**Primary (18 months, 2–3 sub-counties):** connect at least 3,000 people to an appropriate level of support, with at least 70% of higher-level referrals verified complete.

**Secondary**
- Screen at least 5,000 people via app, SMS, USSD and voice
- Recruit, train and credential at least 60 supporters, all under documented supervision
- First supported contact in under 7 days on average
- Clinically meaningful score drop in at least 60% of clients completing a pathway
- Monthly push of indicators to DHIS2
- Works offline and on basic phones with no record loss

## 5. Non-goals

- Replacing specialists, inpatient care or government responsibilities
- Diagnosis or treatment by software (therapy stays human)
- AI or black-box triage: routing is rule-based and explainable
- Sharing identifiable records with the national system (summary indicators only)

## 6. Functional requirements

### F1. Multi-channel front door
Reachable by app (PWA), SMS, USSD menu and voice (IVR), in local languages. Same screening and routing logic behind every channel.

### F2. Screening and crisis check
Short scored screening. A crisis check runs first on every entry and escalates immediately whatever channel or pathway was chosen. Consent captured at intake. **(proposed)** Choice of screening instrument(s) agreed with the clinical adviser.

### F3. Triage and routing
Rule set converts score and flags into one of five routes (crisis, clinician/facility, community supporter, guided self-help, information/signposting). Rules are transparent and auditable.

### F4. Supporter matching
Match to a qualified, available supporter nearby by language, proximity, gender (important for survivors of gender-based violence) and issue type. Only supporters certified for the needed tier are offered.

### F5. Credentialing and supervision
Pipeline with gates: apply and self-screen, train (about eight days plus supervised internship), pass a competency assessment, certify by tier, then ongoing supervision and client feedback. Fidelity drift or red flags trigger retraining or suspension.

Tiers: peer supporters, lay counsellors (the "community bench", structured problem-solving therapy), village health team members, group facilitators, clinicians.

### F6. Sessions and follow-up
Bench-tier sessions guided by the app with a built-in fidelity checklist. Scheduled check-backs for self-help clients. Stable clients graduate to peer or group support. Reminders by SMS for basic-phone users.

### F7. Closed-loop referral
Referral states progress until the receiving facility confirms the person was seen. Timeout alerts prevent people being lost between levels of care.

### F8. Dashboards
| View | User | Shows |
|---|---|---|
| Supervisor | Supervising professional | Helpers, caseloads, missed sessions, stalled referrals, fidelity flags |
| Helper worklist | Community supporter | Own clients, today's sessions, follow-ups, stage per client |
| Facility referral inbox | Facility staff | Incoming referrals, arrived or not, confirm-and-record-outcome |
| District / Ministry | Planners | Screened, helped, referred, improved, by area and time |
| Client view | Person seeking help | Next appointment, progress, reminders (via SMS for basic phones) |

### F9. National data integration
Scheduled push of summary indicators to DHIS2 (tracker / ADX). No identifiable records.

### F10. Offline-first operation
Local storage, change queue and conflict resolution so community workers can operate without a network and sync later.

## 7. Safety, privacy and ethics

- Always-on crisis check, defined escalation protocols, warm handover to the national crisis line, supervisor alerts on stalled cases
- Comply with Uganda's data protection and privacy law
- Role-based access; encryption in transit and at rest; audit log of access to sensitive records; data minimisation
- A person in acute distress should not support others (self-screening in credentialing)
- Work with the Mental Health Act 2018 and the attempted-suicide offence (Penal Code s.210) in mind; get legal advice on handling disclosures **(proposed)**

## 8. Success metrics

Reach (screened, connected), referral completion rate (target 70%), time to first contact (under 7 days), outcome improvement (60% with meaningful score drop), supporters credentialed and supervised (60), data completeness in DHIS2, offline sync loss (zero).

## 9. Timeline

| Phase | Months | Deliverables |
|---|---|---|
| 1. Design and build | 1–6 | Requirements and triage rules; core platform (front door, triage, credentialing, referral, dashboards, sync); local-language channels |
| 2. Pilot and evaluate | 7–12 | Pilot in 2–3 sub-counties; supporters credentialed; DHIS2 data flow; outcome measurement |
| 3. Refine and scale | 13–18 | Pilot refinements, district expansion, replication toolkit, handover plan to government |

Team: product/QA lead, 2–3 developers, part-time clinical adviser, designer, field coordinator, supervising mental health professional, M&E officer.

## 10. Partners

Ministry of Health and district health teams; national and regional referral hospitals; community mental health organisations; academic partners for evaluation; the national crisis line; village health teams, schools, faith and traditional leaders.

## 11. Risks

| Risk | Prob. | Impact | Mitigation |
|---|---|---|---|
| Limited supervision capacity | High | High | Realistic ratios; remote exception-based supervision; time budgeted from the start |
| Fidelity drift as workforce grows | Medium | High | Fidelity checklists, drift flags, refreshers, replication toolkit |
| Financing not sustained | Medium | High | Government ownership planning; closed-loop data to prove value; low unit cost |
| Unreliable connectivity and power | High | Medium | Offline-first; basic-phone channels; summary data only upward |
| Exposure of sensitive data | Low | High | Encryption, RBAC, consent, audit log, summary indicators only |
| Low uptake, especially digital-only | Medium | Medium | Pair with human support; multi-channel; local languages; sensitisation |
| Crisis mishandling by lay workers | Low | High | Always-on crisis check, escalation protocols, supervisor alerts |

## 12. Open questions **(proposed)**

- Which screening tools and scoring thresholds will the routing rules use? (needs the clinical adviser)
- Which pilot sub-counties and languages?
- Who runs the supervision and the crisis-line handover, and under what agreement?
- Which facility and DHIS2 access agreements are needed before the pilot?
- What is the first release (smallest slice of Phase 1) the team can build and test?
