# Product Doc (Constitution)

## Vision
One AI-assisted marketing operating system for SEO, AI-GEO visibility, local trust, SMM, and ads.

## Target
- SMB owners
- Marketing operators
- Agencies with multi-workspace operations

## JTBD
- Increase qualified leads and brand visibility.
- Reduce manual marketing operations cost.
- Provide transparent and explainable AI-driven actions.

## Core stories (v1)
1. Add site and run end-to-end audit.
2. Apply/approve AI recommendations with history.
3. Track AI-GEO visibility and competitor signals.
4. Launch SMM plan with auto-post queue.
5. Monitor ads/GTM and run weekly hypotheses.

## Scope v1
- Included: SEO, AI-GEO baseline, local SEO/NAP, reviews, ads/GTM baseline, SMM baseline.
- Not included: full event-platform migration, full enterprise secret store.

## Non-functional requirements
- Fast page load and robust empty/error states.
- Retry/backoff and connector health degradation modes.
- Reproducible release scripts and smoke gates.

## Security & compliance
- Strong secret policy and rotation.
- No secrets/PII in logs or public artifacts.
- RBAC + workspace isolation.
- Rate-limit for auth and write APIs.

## Analytics baseline
- Audit runs, recommendation apply rate.
- AI-GEO visibility trend + confidence buckets.
- SMM post throughput and engagement.
- Ads/GTM trend and hypothesis impact.

## Feedback & legal
- In-app issue capture + roadmap iteration loop.
- Public showcase uses restricted license and disclaimer.
