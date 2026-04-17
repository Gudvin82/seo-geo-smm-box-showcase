# SEO / GEO / SMM Box - Project Context

## Product in one paragraph
SEO / GEO / SMM Box is an AI-assisted marketing platform for local businesses and agencies.
The system combines technical SEO, AI-GEO visibility, local SEO/NAP, reviews, ads, GTM analytics,
hypotheses engine, and SMM automation in one product.

## Who uses it
- Business owner: sees business KPIs and approves high-risk actions.
- Marketing operator: runs audits, hypotheses, campaigns, and autopilot workflows.
- Admin/integrator: configures infrastructure, integrations, users, and security policy.

## Repository structure
- `backend/`: FastAPI app, SQLAlchemy models, routers, services, alembic migrations.
- `frontend/`: React + TypeScript + Vite SPA.
- `docs/`: product, ops, release, and security documentation.
- `scripts/`: runbooks, smoke tests, release pack, deploy automation.

## Critical boundaries (do not change casually)
- Auth/session/revocation and rate limit runtime in backend security modules.
- Alembic migration history and DB schema compatibility.
- Secrets encryption/decryption flow and key rotation scripts.
- Workspace isolation and RBAC enforcement.

## Local run and deploy
- Local dev: `docker compose up -d --build`
- Security preflight: `bash scripts/security_preflight.sh .env`
- Full green gate: `RUN_SMOKE=true BASE_URL=http://127.0.0.1:8012 EMAIL=... PASSWORD=... bash scripts/green_full.sh`
- Release pack: `bash scripts/release_pack.sh`

## How to work with this codebase
- Work by sessions with explicit scope and outcome.
- Keep changes incremental and verifiable (build/smoke/tests).
- Never commit `.env`, credentials, dumps, personal data.
- For public showcase, use a separated sanitized repository without core backend logic.
