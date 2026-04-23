---
name: spec-driven-development
description: "Run feature work through a spec-driven development loop: identify feature boundaries, create or refine feature-level AI specs, execute tasks against the approved specs, review outcomes, iterate when reality changes, and commit only after validation passes. Use this whenever the user wants to work from specs as the control document for implementation, especially when they want a draft → refine → execute → review/iterate/commit workflow. Use ai-spec-writer when the need is only to create or polish the feature specs themselves."
---

# Spec-Driven Development

Use feature-level AI specs as the control documents for implementation.

This skill governs the workflow around specs, not just the spec-writing format. It helps turn user requests into one or more feature specs, refine those specs into an execution-ready state, run the work against the specs, review the outcome, and iterate until the implementation and the spec agree.

## Relationship to `ai-spec-writer`

Use `ai-spec-writer` for the spec artifact itself:
- splitting a request into feature-level specs
- drafting each spec
- refining each spec's scope, tasks, and validation

Use this skill for the broader lifecycle:
- deciding when specs are needed
- sequencing spec creation and refinement
- using approved specs as execution contracts
- updating specs when reality changes
- reviewing implementation against the specs
- validating, iterating, and committing

If a user asks only for a spec, load `ai-spec-writer` and stop there unless they also want execution.

## Core rule

A spec is feature-level.
- One feature = one spec.
- Multiple distinct features = multiple specs.
- If features depend on one another, note sequencing explicitly.
- Do not hide multiple independent features inside one oversized spec.
- Each spec should carry a visible spec status, and each task should carry a task status, so progress can be tracked directly in the spec files.

## Workflow

### Phase 1: Identify and split features

Start by determining whether the request contains:
- a single feature
- multiple distinct features
- one umbrella initiative that still needs multiple feature-level specs underneath it

When the request contains several features:
- create a feature list
- split work into separate specs
- note dependencies and preferred execution order
- avoid bundling unrelated work just because it arrived in one message

### Phase 2: Design the solution

Before finalizing specs for non-trivial work, produce or update shared design documents that can be reused across multiple feature specs.

Use separate design docs for:
- architecture overviews
- sequence diagrams / request or event flows
- implementation considerations, tradeoffs, constraints, and integration notes

Keep these documents separate from feature specs because multiple specs may depend on the same design context.

Default location:
- `docs/design/index.md` for the browsable design index
- `docs/design/architecture/<design-slug>.md`
- `docs/design/sequences/<sequence-slug>.md`
- optional shared implementation notes in `docs/design/implementation/<topic-slug>.md`

In this phase:
- inspect the existing system shape
- create or update `docs/design/index.md` as the top-level map of shared design documents
- document reusable architecture decisions once
- capture end-to-end flows in sequence docs
- record implementation considerations that several specs may need
- link relevant design docs from the feature specs
- do not require design docs to maintain giant exhaustive related-spec lists in complex projects; prefer spec-to-design links plus the design index as the primary navigation path

### Phase 3: Generate the specs

Use `ai-spec-writer` behavior to create one spec per feature.

Each spec should define:
- what
- why
- constraints
- current state
- relevant files
- existing patterns to follow
- tasks with file touch points and per-task verification
- overall validation

Store specs in the project under `docs/specs/` so the workflow has a stable place to find, refine, execute against, and review them later. Prefer one spec file per feature. Use `docs/specs/<feature-slug>.md` for feature specs and `docs/specs/index.md` for the feature-set overview unless the user explicitly wants different names.

If repo context is available, inspect it before finalizing the spec.
If information is missing, write the best grounded version and mark assumptions/open questions explicitly.

### Phase 4: Review and refine with the user

Treat the first draft as a working document, not a final answer.

Refinement should:
- answer open questions where possible
- tighten scope boundaries
- remove implied but unwanted work
- break large tasks into smaller execution units
- clarify dependencies between tasks or specs
- update validation so it reflects the actual acceptance bar

A spec is ready for execution when the task list is concrete enough that an agent can act without guessing about scope.

### Phase 5: Execute against the specs

Use the approved spec or specs as execution contracts.

Execution rules:
- work from the task list, not from memory of a casual summary
- keep the implementation bounded to the spec
- if reality changes, update the spec rather than silently drifting
- complete and verify tasks one by one
- preserve evidence of verification in a concise, operator-friendly way
- if multiple specs exist, execute in dependency order unless safe parallelism is explicitly identified

When a hidden prerequisite appears:
- update the relevant spec with the prerequisite task or note
- explain why the spec changed
- then continue

### Phase 6: Review implementation against the specs

After execution, compare what was actually built against the approved specs.

Check for:
- missing requirements
- accidental scope expansion
- mismatches between implementation and current-state assumptions
- incomplete task verification
- validation gaps
- regressions introduced while satisfying the spec

Do not assume the work is done just because code changed.

### Phase 7: Iterate and commit

If review reveals gaps:
- revise the spec, the implementation, or both
- update spec status and affected task statuses to reflect the new reality
- rerun the needed validations
- repeat until the implementation satisfies the approved spec

Commit only when:
- the implemented work matches the intended feature scope
- task-level verification is complete
- the relevant task statuses are `Done`
- overall validation passes
- spec status is ready to move to `Complete`
- any spec updates caused by implementation discoveries are reflected in the final document

## Operating guidance

### When to stop after spec drafting

Stop after drafting/refining specs when:
- the user asked only for specs
- execution should be deferred for approval
- open questions block safe implementation

### When to continue into execution

Continue into execution when:
- the user wants the tasks run
- the specs are sufficiently concrete
- required context is available
- no blocking open questions remain, or assumptions are explicitly accepted

### Handling multiple specs

When several feature specs are produced:
- store them together under `docs/specs/`
- present them as a feature set
- label dependencies clearly
- make it obvious whether they should be done serially or can be parallelized
- keep task ownership within the correct spec
- review each feature against its own validation criteria before declaring the whole initiative done

## Quality bar

A good spec-driven workflow:
- produces the right number of specs for the requested features
- keeps each spec feature-scoped and execution-ready
- makes refinement explicit rather than implicit
- uses the specs during execution instead of abandoning them after drafting
- updates the specs when new reality is discovered
- distinguishes per-task verification from whole-feature validation
- keeps navigation practical by relying primarily on spec-to-design links rather than forcing large reverse indexes in shared design docs
- only commits after the approved scope is actually satisfied

## Good behavior patterns

### Good
- Split `add Teams auth` and `add Discord retry handling` into separate specs if they are separate features.
- Refine a spec after reading the real route and service files.
- Pause execution when an unanswered open question would change architecture.
- Update the spec when a hidden migration step is discovered.
- Review finished work against the validation section before committing.

### Bad
- Treating a spec as a disposable brainstorming note.
- Executing from memory instead of the approved task list.
- Silently doing adjacent cleanup outside the agreed feature scope.
- Keeping multiple distinct features in one giant spec.
- Committing code before reconciling implementation with the spec.

## Trigger examples

Use this skill for prompts like:
- `Let's do this feature with spec-driven development.`
- `Write the specs, refine them with me, then execute the tasks and get it ready to commit.`
- `Use the spec as the source of truth while implementing this feature.`
- `Split this initiative into feature specs, then work through them in order.`
- `Implement against the approved spec and update it if reality changes.`

Do not prefer this skill when the real ask is only:
- `Write a spec for this feature.`
- `Turn this request into separate feature-level specs.`
- `Polish this spec and improve the task breakdown.`

Those narrower artifact-creation requests belong to `ai-spec-writer`.

## Recommended output patterns

When useful, structure responses by workflow phase:
- `Feature breakdown`
- `Draft spec(s)`
- `Open questions`
- `Refined task plan`
- `Execution status`
- `Validation results`
- `Ready to commit`

This makes the workflow legible to both the user and any downstream agent.
