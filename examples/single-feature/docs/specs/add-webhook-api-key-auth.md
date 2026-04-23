# AI Spec: Add webhook API key authentication

**Status:** Draft

## What
- Add API key validation for inbound webhook requests before request handling continues.

## Why
- Prevent unauthenticated callers from reaching webhook business logic.
- Make the security boundary explicit and easy to review.

## Constraints

### Must
- Reject missing or invalid API keys before normal webhook processing.
- Keep the implementation bounded to the webhook path.
- Follow the existing route/dependency pattern already used by the service.

### Must not
- Change unrelated routes or background jobs.
- Mix webhook business logic into the authentication helper.
- Introduce a large auth refactor for a single-route feature.

### Out of scope
- Rotating API keys automatically.
- Replacing API keys with OAuth or JWT.
- Building a full admin UI for key management.

### Current state
- The application exposes a webhook route, but inbound auth enforcement is not yet implemented.
- Existing tests cover the happy path but do not assert unauthorized behavior.

#### Related design docs
- `docs/design/index.md` — top-level design map for this example
- `docs/design/architecture/webhook-api-key-auth.md` — auth boundary and component responsibilities

#### Relevant files
- `app/routes/webhooks.py` — inbound webhook endpoint
- `app/security/api_keys.py` — validation helper or dependency
- `tests/test_webhooks_auth.py` — route-level auth coverage
- `settings.py` — API key configuration source

#### Existing patterns to follow
- Use the service's existing route dependency pattern rather than inline ad-hoc checks.
- Keep request validation small and reusable.

## Tasks

### Task 1: Inspect the current webhook route and configuration path
**Status:** Not Started

**What**
- Confirm the current webhook route, how configuration is loaded, and the cleanest insertion point for auth validation.

**Files**
- `app/routes/webhooks.py`
- `settings.py`

**Verify**
- Document the current request path and identify the exact layer where auth should be enforced.

### Task 2: Add bounded API key validation
**Status:** Not Started

**What**
- Implement a small validation helper or dependency that checks the inbound header and rejects unauthorized requests.

**Files**
- `app/routes/webhooks.py`
- `app/security/api_keys.py`
- `settings.py`

**Verify**
- Run `pytest tests/test_webhooks_auth.py -q` and confirm missing or invalid keys return `401`.

### Task 3: Add regression coverage for authorized and unauthorized requests
**Status:** Not Started

**What**
- Add tests for valid, invalid, and missing API keys without changing unrelated route behavior.

**Files**
- `tests/test_webhooks_auth.py`

**Verify**
- Run `pytest tests/test_webhooks_auth.py -q` and confirm all route auth cases pass.

## Validation
- Unauthorized webhook requests are rejected before business logic executes.
- Valid webhook requests still reach the existing handler successfully.
- The change remains bounded to the intended route and config surface.

## Notes for executor
- If the route already uses a dependency injection pattern, reuse it instead of adding a one-off middleware.
