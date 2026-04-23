# AI Spec: Discord delivery retry handling

**Status:** Draft

## What
- Add bounded retry behavior for transient Discord delivery failures.

## Why
- Improve reliability for temporary network or API failures without turning retries into silent message storms.
- Make failure handling easier to reason about and test.

## Constraints

### Must
- Retry only transient failures that are likely to succeed on a subsequent attempt.
- Keep retry limits explicit and bounded.
- Preserve clear error reporting when retries are exhausted.

### Must not
- Retry permanent failures indefinitely.
- Hide the final failure from operators or logs.
- Bundle unrelated queue redesign work into this feature.

### Out of scope
- Full dead-letter queue implementation.
- Provider abstraction redesign.
- Retry logic for non-Discord transports.

### Current state
- Discord delivery exists, but transient failure handling is either missing or too implicit to trust.

#### Related design docs
- `docs/design/index.md` — optional shared design map when this spec lives in a larger project
- `docs/design/implementation/transport-retries.md` — optional shared retry considerations

#### Relevant files
- `app/transports/discord.py` — Discord send logic
- `app/services/delivery.py` — higher-level dispatch behavior
- `tests/test_discord_delivery.py` — delivery and retry coverage

#### Existing patterns to follow
- Keep retry policy configuration explicit and testable.
- Prefer small helper functions over nested retry logic inside route handlers.

## Tasks

### Task 1: Inspect current Discord failure handling
**Status:** Not Started

**What**
- Confirm how Discord send failures are classified today and where retry behavior should live.

**Files**
- `app/transports/discord.py`
- `app/services/delivery.py`

**Verify**
- Document the current failure path and identify the bounded retry insertion point.

### Task 2: Implement bounded retry logic for transient failures
**Status:** Not Started

**What**
- Add limited retry behavior with explicit stop conditions and final failure propagation.

**Files**
- `app/transports/discord.py`
- `app/services/delivery.py`

**Verify**
- Run `pytest tests/test_discord_delivery.py -q` and confirm transient failures retry while permanent failures do not.

### Task 3: Add focused regression tests
**Status:** Not Started

**What**
- Add tests covering transient retry success, retry exhaustion, and permanent failure behavior.

**Files**
- `tests/test_discord_delivery.py`

**Verify**
- Run `pytest tests/test_discord_delivery.py -q` and confirm all retry cases pass.

## Validation
- Transient Discord failures retry within explicit bounds.
- Permanent failures do not retry endlessly.
- Final failures remain visible to operators and callers.
