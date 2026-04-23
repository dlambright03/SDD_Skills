# AI Spec: Teams gateway authentication

**Status:** Draft

## What
- Add authentication validation for inbound Microsoft Teams gateway requests before request handling continues.

## Why
- Prevent unauthenticated or malformed transport requests from reaching the application route.
- Align the Teams transport path with expected security requirements.

## Constraints

### Must
- Validate inbound Teams auth before downstream processing.
- Follow the existing gateway route and transport service architecture.
- Preserve valid request behavior for authorized Teams traffic.

### Must not
- Change unrelated message orchestration behavior.
- Refactor Discord or email transport while implementing this feature.
- Introduce broad gateway redesign work.

### Out of scope
- Reworking outbound Teams formatting.
- Overhauling the entire auth stack for all transports.

### Current state
- Teams handling exists, but auth enforcement must be added or tightened in the inbound path.

#### Related design docs
- `docs/design/index.md` — optional shared design map when this spec lives in a larger project
- `docs/design/architecture/teams-gateway-auth.md` — shared transport/auth architecture context

#### Relevant files
- `app/routes/teams.py` — inbound Teams route handling
- `app/services/transports/teams.py` — Teams-specific transport logic
- `tests/test_teams_gateway.py` — route-level Teams tests

#### Existing patterns to follow
- Follow the route normalization and service dispatch pattern used by other transport endpoints.

## Tasks

### Task 1: Inspect the current Teams route and auth handling
**Status:** Not Started

**What**
- Confirm the current inbound request path, auth checks, and failure behavior.

**Files**
- `app/routes/teams.py`
- `app/services/transports/teams.py`

**Verify**
- Document the current flow and identify the correct insertion point for auth validation.

### Task 2: Add bounded auth validation to the Teams path
**Status:** Not Started

**What**
- Implement request validation in the correct route or service layer without broad refactors.

**Files**
- `app/routes/teams.py`
- `app/services/transports/teams.py`
- `tests/test_teams_gateway.py`

**Verify**
- Run `pytest tests/test_teams_gateway.py -q` and confirm unauthorized requests are rejected.

## Validation
- Unauthorized Teams requests are rejected before normal processing.
- Valid Teams requests still work.
- No unrelated transports regress.
