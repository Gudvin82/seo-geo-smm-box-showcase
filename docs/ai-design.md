# AI Design

## AI roles in product
- SEO auditor
- AI-GEO visibility analyst
- Content/AEO generator
- Review reply assistant
- Ads/GTM hypothesis assistant
- SMM planner and copy assistant

## Guardrails
- High-risk actions require approval (or explicit autopilot policy).
- AI cannot modify auth, billing, and security policy directly.
- Every AI-generated action should be traceable in history/audit logs.

## Data access policy
- AI gets only required workspace/site scope.
- Sensitive credentials are never exposed in prompts.
- PII and secrets are excluded from logs and public artifacts.

## Prompt/runtime policy
- Human-readable outputs first.
- Confidence and limitation markers for measurement modules.
- Deterministic fallback behavior when provider/API fails.

## Future upgrades
- Better provider provenance for AI visibility checks.
- Stronger evidence/snapshot model for reproducibility.
- Cost-aware routing and provider strategy.
