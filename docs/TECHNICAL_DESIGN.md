# MindBridge: Technical Design

Version 0.2 · Draft · Based on Edith Musasizi's proof of concept (24/06/2026)

Stack, architecture and security choices below come from the proof of concept. Items marked **(proposed)** are additions for the team to confirm.

## 1. Architecture

Layered, with four access channels, an offline sync layer, a modular backend, an encrypted database and an outward DHIS2 connection.

```
 Clients on basic phones          Workers, supervisors, facility staff
   SMS · USSD · IVR                     Angular PWA (offline-first)
        │                                      │
        ▼                                      ▼
 Messaging/voice gateway             Sync layer (IndexedDB + change queue)
        └───────────────┬──────────────────────┘
                        ▼
              Spring Boot API (stateless, behind load balancer)
   ┌──────────┬───────────────┬────────────────┬──────────────┐
   │ Screening│ Triage and    │ Credentialing  │ Closed-loop  │
   │ & intake │ matching      │ & supervision  │ referral     │
   ├──────────┼───────────────┼────────────────┼──────────────┤
   │ Sessions │ Peer/group    │ Client         │ Dashboards & │
   │          │ coordination  │ engagement     │ analytics    │
   └──────────┴───────────────┴────────────────┴──────────────┘
                        │
                  PostgreSQL 16 (encrypted)
                        │
              Integration job ──► DHIS2 (summary indicators)
              Escalation ───────► National crisis line
```

## 2. Technology stack

| Layer | Technology | Rationale (from the PoC) |
|---|---|---|
| Frontend | Angular 17+ PWA, TypeScript, service workers, IndexedDB | One code base, runs offline on low-cost devices, no app store |
| Backend | Spring Boot 3.2+, Java 21 LTS, token-based security | Robust, role-based access for several user types |
| Database | PostgreSQL 16 | Reliable relational store for encrypted records |
| Channels | SMS, USSD, IVR via provider API (e.g. Africa's Talking) | Reaches basic phones in local languages |
| Integration | DHIS2 Web API (tracker / ADX) | Avoids a parallel data silo |
| Infrastructure | Docker, Linux, regional or on-premise hosting | Portable, low cost, data-residency friendly |

## 3. Modules

| Module | Responsibility |
|---|---|
| Screening and intake | Consent, scored screening, crisis check, channel-independent |
| Triage and matching | Rules engine to route; match supporters by language, location, gender, issue |
| Credentialing and supervision | Applicant to certified supporter lifecycle; supervision tied to active status |
| Session management | Sessions, fidelity checklist, outcomes, scheduled follow-ups |
| Closed-loop referral | Referral state machine with timeout alerts |
| Peer and group coordination | Graduation to ongoing peer or group support |
| Client engagement | SMS reminders, check-backs |
| Dashboards and analytics | Role-specific views, pre-aggregated indicators, DHIS2 export |

## 4. Key design decisions

**Crisis check first.** Every entry on every channel runs the crisis check before anything else. It is a shared service, not per-channel logic.

**Rules, not ML.** Triage rules are stored as versioned, auditable configuration. Every routing decision records the rule version and inputs so it can be explained.

**Referral state machine.** Proposed states **(proposed)**: `CREATED → SENT → ACKNOWLEDGED → ATTENDED (closed)`, with `TIMED_OUT` and `CANCELLED`. Only a facility confirmation reaches `ATTENDED`; timeouts raise alerts to the supervisor.

**Offline-first.** Data is written locally first, queued, then synced with conflict resolution when a connection returns. Offline and sync behaviour is tested under simulated connectivity loss.

**Summary indicators only to DHIS2.** Identifiable records never leave the system. Reporting is served from pre-aggregated indicators, which helps both privacy and performance.

## 5. Data model (proposed)

Core entities, to be refined with the clinical adviser:

- `Client` (pseudonymous id, language, channel, consent, contact reference)
- `Screening` (client, instrument, answers, score, crisis flag, channel, timestamp)
- `RoutingDecision` (screening, route, rule version, timestamp)
- `Supporter` (user, tier, status, languages, location, gender, capacity)
- `Credential` / `TrainingRecord` / `CompetencyAssessment` (supporter, stage, result, certified tier)
- `Supervision` (supervisor, supporter, notes, fidelity flags)
- `Match` (client, supporter, reason, status)
- `Session` (match, date, fidelity checklist, outcome score)
- `Referral` (client, facility, state, timestamps, confirmation, outcome)
- `Facility`, `Supervisor`, `User` / `Role`
- `AuditLog` (who accessed what, when)
- `Indicator` (period, area, metric, value, DHIS2 sync status)

## 6. Roles and access

Client, community supporter, supervisor, facility staff, district/Ministry user, administrator. Authorisation is enforced server-side by role; each role sees only what it needs (see the dashboards table in the PRD).

## 7. Security and data protection

- Comply with Uganda's data protection and privacy law
- Token-based authentication; role-based authorisation
- Encryption in transit and at rest; consent at intake; audit log of access to sensitive records
- Data minimisation; summary indicators only to the national system
- Defined protocols for crisis-related information
- Regional or on-premise hosting to meet data-residency needs
- **(proposed)** Secrets in a vault or environment, never in the repo; pseudonymous client ids on SMS/USSD channels; regular security review before the pilot

## 8. Scalability and performance

- Stateless backend behind a load balancer, scale horizontally
- Offline batching smooths spikes and keeps live load low
- Cache reference data (supporter availability, routing rules)
- Index the high-volume queries (screening, matching, referral lookups)
- Message and voice traffic handled asynchronously through queues

## 9. Development and deployment

- Git with feature branches and code review
- CI/CD that builds, tests and packages on every change
- Unit, integration and end-to-end tests, including authentication and referral flows
- Docker containers; separate dev, staging and production environments
- Monitoring and error reporting

## 10. Suggested build order (proposed)

1. Repo, Docker setup, CI, auth and roles
2. Screening, crisis check and triage rules (needs the clinical adviser)
3. Supporter credentialing and matching
4. Sessions with fidelity checklist
5. Closed-loop referral and facility inbox
6. Offline-first sync in the PWA
7. SMS / USSD / IVR channels
8. Dashboards and DHIS2 export
9. Security review, pilot hardening

## 11. Open technical questions

- USSD/SMS provider, shortcodes and costs in Uganda
- DHIS2 instance, metadata and access agreement
- Hosting location and data-residency requirements
- Conflict-resolution rules for offline edits
- Local languages and translation workflow for all channels
