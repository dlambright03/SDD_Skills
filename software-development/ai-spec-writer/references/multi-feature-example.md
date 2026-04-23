# Multi-feature request splitting example

## Example user request

"I want to add Microsoft Teams auth to the gateway, improve retry handling for Discord delivery failures, and clean up the query ranking fallback for bad asset matches."

## Correct feature split

This should normally become **three feature-level specs**, not one:

1. **Teams gateway authentication**
   - distinct transport/security feature
2. **Discord delivery retry handling**
   - distinct reliability/transport feature
3. **Query ranking fallback hardening**
   - distinct retrieval/ranking behavior feature

Even if these features touch related infrastructure, they have different goals, risks, files, and validation criteria.

## Example feature set wrapper

```markdown
# Feature Spec Set: Gateway and ranking improvements

## Feature list
1. Teams gateway authentication
2. Discord delivery retry handling
3. Query ranking fallback hardening
```

---

## Example feature spec 1

```markdown
# AI Spec: Teams gateway authentication

## What
- Add authentication validation for inbound Microsoft Teams gateway requests before request handling continues.

## Why
- Prevent unauthenticated requests from reaching the app route.
- Align the Teams transport path with expected security requirements.

## Constraints

### Must
- Validate inbound Teams auth before downstream processing.
- Follow the existing gateway/transport architecture.

### Must not
- Change unrelated message orchestration behavior.
- Break local non-Teams development flows without an explicit fallback design.

### Out of scope
- Reworking Discord transport.
- Broad auth refactors outside the Teams path.

### Current state
- Teams handling exists, but auth enforcement behavior must be confirmed from the codebase.

#### Relevant files
- `app/routes/teams.py` — inbound Teams route handling
- `app/services/transports/teams.py` — Teams-specific transport logic

#### Existing patterns to follow
- Follow the existing request normalization and service dispatch pattern used by the app's transport routes.

## Tasks

### Task 1: Inspect the current Teams route and auth handling
**What**
- Confirm the current inbound request path, auth checks, and failure behavior.

**Files**
- `app/routes/teams.py`
- `app/services/transports/teams.py`

**Verify**
- Document the current flow and identify the exact insertion point for auth validation.

### Task 2: Add bounded auth validation to the Teams request path
**What**
- Implement request validation in the correct route/service layer without broad refactors.

**Files**
- `app/routes/teams.py`
- `app/services/transports/teams.py`

**Verify**
- Run the relevant tests or smoke helper and confirm unauthorized requests are rejected.

## Validation
- Unauthorized Teams requests are rejected before normal processing.
- Existing valid Teams request flow still works.
- No unrelated transports regress.
```

## Why this split is correct

This feature should not be merged with Discord retries or ranking fallback because:
- auth/security work has different acceptance criteria than retry behavior
- retry behavior has different files and test surfaces than ranking logic
- ranking changes are product/retrieval behavior, not transport or auth behavior

A single giant spec would make review, execution, and validation less precise.
