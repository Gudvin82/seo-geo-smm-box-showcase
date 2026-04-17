# System Architecture Notes

## Stack
- Backend: Python + FastAPI + SQLAlchemy + Alembic
- Frontend: React + TypeScript + Vite
- Data: PostgreSQL (+ optional Redis for queue/cache)
- Deploy: Docker Compose (on-prem compatible)

## Main runtime components
- API app: business endpoints and orchestration.
- Worker/scheduler: async jobs and automations.
- DB: core product state, audits, integrations, events, metrics.
- Optional redis: queues, short-lived state.

## External integrations
- CMS: WordPress (+ extensible adapters)
- Maps/reviews/ads/CRM connectors
- AI providers via abstracted provider interface

## Key decisions
- Workspace and RBAC are first-class entities.
- Security preflight and release gates are mandatory scripts.
- Measurement modules expose quality flags and limitations.
- Public showcase must not contain full proprietary backend logic.

## Constraints
- Preserve migration continuity and backward compatibility.
- Do not store secrets in source control.
- Keep provider failures isolated via retries and health scoring.
