# Architecture Design: Webhook API key authentication

**Status:** Draft

## Purpose
- Define where inbound webhook API key validation should happen so the feature spec can stay focused on implementation and verification.

## Scope
- Covers a FastAPI-style webhook route, its auth dependency, and failure behavior.

## Consumers
- `docs/specs/add-webhook-api-key-auth.md`

## System context
- External systems send POST requests to a webhook endpoint.
- The application should reject unauthorized requests before business logic runs.

## Components and responsibilities
- `app/routes/webhooks.py` — receives the inbound request and applies the auth dependency or validation guard
- `app/security/api_keys.py` — validates the provided API key against configured expectations
- `tests/test_webhooks_auth.py` — proves allowed and denied behavior

## Interfaces and boundaries
- Accept the API key from a request header such as `X-API-Key`.
- Return `401 Unauthorized` for missing or invalid keys.
- Do not move business logic into the auth layer.

## Architecture considerations
- Prefer a small reusable validation helper or route dependency over inline repeated checks.
- Keep the auth boundary narrow so unrelated routes are not changed by this feature.

## Risks
- Accidentally protecting local dev or health-check routes that are intentionally unauthenticated.
- Duplicating validation logic across multiple routes.

## Open questions
- Should local development support a fallback key from `.env`, or should the endpoint stay disabled when no key is configured?
