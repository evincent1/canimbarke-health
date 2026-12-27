# Proposed solution design

| Product line | Users | Proposed functions |
|---|---|---|
| Guests | Passengers | Symptom logging, virtual triage and consults, alerts, post-cruise follow-up, record continuity |
| @ Sea Crew | Crew | Daily check-ins, mental health journaling, stress tracking, leadership wellness dashboards, onboard triage |
| HQ | Shoreside staff | Telehealth for remote and hybrid teams, preventive reminders, burnout and stress modules |

```mermaid
flowchart TD
  G[Guest app - proposed] --> P[Unified wellness platform - proposed]
  C[Crew tools - proposed] --> P
  H[HQ tools - proposed] --> P
  P --> E[EHR via FHIR - concept]
  P --> D[Real-time dashboards - concept]
```
All components are conceptual. None has been implemented.
