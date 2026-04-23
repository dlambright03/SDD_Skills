---
name: ai-spec-writer
description: Create and refine feature-level AI specs that define exact boundaries, rationale, current-state context, task-level file touch points, and concrete validation criteria for agent-executed work. Use this whenever the user wants a spec, implementation brief, task contract, or scope document for one or more features — especially if they mention boundaries, must/must not rules, out-of-scope items, current state, relevant files, existing patterns, task breakdowns, or per-task verification. If the request is about the end-to-end workflow of drafting, executing, reviewing, and committing against specs, use spec-driven-development.
---

# AI Spec Writer

Write a crisp, execution-ready AI spec that tells an AI agent exactly what to do, why it matters, what constraints apply, what existing code/context must be respected, and how success will be validated.

The goal is not to produce a vague product brief. The goal is to produce a bounded working spec that reduces agent drift, overreach, and hidden assumptions.

A spec should be written at the **feature level**. One feature = one spec. If the user asks for several distinct features, split the request into multiple specs rather than forcing unrelated work into one oversized document.

This skill is responsible for the **spec artifact itself**: drafting it, splitting multi-feature requests into multiple specs, and refining the spec until it is ready to guide execution.

It is **not** the owner of the full execution lifecycle. If the user wants to run the broader workflow of drafting specs, executing tasks, reviewing results, iterating, and committing, use `spec-driven-development`.

## Workflow

### Phase 1: Identify feature boundaries

Start by deciding whether the user described:
- one feature that should produce one spec, or
- multiple distinct features that should produce multiple specs

When multiple features are requested:
- split them into separate feature-level specs
- keep each spec independently executable and reviewable
- avoid combining loosely related features just because they touch the same subsystem
- if sequencing matters, note dependencies between specs explicitly

### Phase 2: Draft the spec

For each feature, produce a first-pass AI spec.

Before embedding architecture or flow detail directly in a spec, check whether that information belongs in a shared design document instead. Architecture diagrams, sequence diagrams, and broad implementation considerations should usually live outside the spec in reusable design docs, with the feature spec linking to them.

Your job in this phase:
- identify the requested feature outcome
- capture the rationale
- define boundaries
- inspect available repo/file context
- reference any relevant shared design docs
- produce an initial task breakdown
- surface assumptions and open questions explicitly

Do not wait for perfect information before drafting. Produce the best grounded spec you can, but mark uncertainty clearly.

### Phase 3: Refine the spec

Work with the user to improve the spec before execution or handoff.

In this phase:
- answer or surface open questions
- tighten vague requirements
- split large tasks into smaller execution units
- correct file paths or implementation assumptions after inspection
- move items between Must, Must not, and Out of scope when boundaries become clearer
- update validation so success criteria match the real goal

The refined spec should be more executable than the initial draft.

## Core principles

- Be specific enough that a capable agent can execute without guessing.
- Preserve clear boundaries so the agent does not expand scope on its own.
- Separate facts from assumptions.
- Ground the spec in the actual current state whenever files or repo context are available.
- Prefer exact file paths, interfaces, commands, and verification steps over general prose.
- If information is missing, name the gap explicitly instead of inventing details.

## When writing the spec

### 1) Understand the request

First determine:
- what needs to be built, changed, or investigated
- why the user wants it
- what constraints or guardrails already exist
- whether there is repo/file context to inspect
- what level of execution detail the user expects

If context is available through tools, inspect it before writing the spec. Do not ask the user to restate information that can be retrieved directly.

### 2) Ground the spec in current state

When the task touches an existing project, inspect relevant files and patterns before drafting.

Capture:
- relevant files or directories
- current implementation status
- important architecture or workflow patterns to follow
- known limitations, TODOs, or risks already visible in the code/docs

If you could not inspect the codebase, say so clearly in `Current state`.

### 3) Turn requirements into explicit boundaries

Translate the user's request into concrete constraints.

Always separate:
- **Must** — required outcomes or non-negotiable rules
- **Must not** — forbidden approaches or side effects
- **Out of scope** — tempting adjacent work that should not be done in this spec

Add only constraints that materially shape implementation. Avoid filler.

### 4) Break the work into task slices

Each task should be a meaningful execution unit, not an abstract phase.

For every task, include:
- **What** — the concrete change or deliverable
- **Files** — exact files to create/modify/review when known; otherwise say what file area must be identified
- **Verify** — the command, test, smoke check, or observable result that proves the task is complete

Tasks should be ordered and scoped so an agent can execute them sequentially.

### 5) End with real validation

`Validation` should answer: how will we know the whole spec succeeded?

Include:
- objective checks where possible
- user-visible success criteria
- smoke tests, tests, or review checks
- any required follow-up verification in local/dev/prod-like environments

## Writing rules

- Use markdown.
- Use the exact section structure below.
- Keep wording concrete and operational.
- Prefer bullets over long paragraphs.
- Write specs at the feature level.
- If the request contains multiple features, produce multiple specs.
- Save specs inside the project folder under `docs/specs/` so downstream spec-driven workflow steps can discover and reuse them.
- Prefer one spec file per feature.
- Use deterministic filenames: each feature spec should normally be `docs/specs/<feature-slug>.md`.
- For multi-feature work, use `docs/specs/index.md` for the spec-set overview unless the user requests a clearer alternate name.
- Mark assumptions explicitly with `Assumption:`.
- Mark unknowns explicitly with `Open question:`.
- Do not hide uncertainty behind confident language.
- Do not include implementation details that conflict with known repo patterns.
- Do not invent file paths, commands, or current-state facts.

## Status conventions

Every spec should include a spec-level status and every task should include a task-level status.

Use these default **spec statuses**:
- `Draft`
- `Approved`
- `In Progress`
- `Ready for Review`
- `Complete`
- `Blocked`

Use these default **task statuses**:
- `Not Started`
- `In Progress`
- `Blocked`
- `Done`

Use these statuses to make the workflow legible to both humans and agents. If the user wants a different status vocabulary, follow the user's convention consistently.

## Required output format

When the request is for a single feature, write it as its own markdown file under `docs/specs/` in the project folder, then use this structure:

```markdown
# AI Spec: [Short title]

**Status:** Draft

## What
- [What needs to happen]

## Why
- [Why this work matters]

## Constraints

### Must
- [Required behavior, scope boundary, or hard requirement]

### Must not
- [Forbidden behavior, implementation, or side effect]

### Out of scope
- [Explicitly excluded work]

### Current state
- [Short summary of what exists now]

#### Related design docs
- `docs/design/index.md` — top-level map of shared design documents
- `docs/design/architecture/<design-slug>.md` — shared architecture context
- `docs/design/sequences/<sequence-slug>.md` — shared flow/sequence context
- `docs/design/implementation/<topic-slug>.md` — shared implementation considerations

Feature specs should link to the design docs they depend on. Do not require every shared design doc to keep a full back-reference list of all consuming specs.

#### Relevant files
- `path/to/file` — why it matters

#### Existing patterns to follow
- [Pattern, convention, or architecture detail]

## Tasks

### Task 1: [Short task name]
**Status:** Not Started

**What**
- [Concrete task]

**Files**
- `path/to/file`

**Verify**
- [Command, test, or observable check]

### Task 2: [Short task name]
**Status:** Not Started

**What**
- [Concrete task]

**Files**
- `path/to/file`

**Verify**
- [Command, test, or observable check]

## Validation
- [Whole-spec success criterion]
- [Test or smoke check]
- [Review or acceptance criterion]
```

When the request contains multiple features, place the related files under `docs/specs/`: one feature-level spec file per feature, plus an optional index/spec-set file if helpful. Produce a short feature list first, then a separate full spec for each feature.

```markdown
# Feature Spec Set: [Project or request name]

**Status:** Draft

## Feature list
1. [Feature A]
2. [Feature B]
3. [Feature C]

---

# AI Spec: [Feature A]
[full spec]

---

# AI Spec: [Feature B]
[full spec]
```

Do not merge separate features into one spec unless the user explicitly wants a shared umbrella spec.

## Quality bar

Before finalizing, check that the spec:
- explains both the work and the reason for the work
- contains concrete scope boundaries
- reflects the actual current state when context was available
- links to relevant shared design docs when architecture or flow context matters
- gives file-level guidance where possible
- gives verification criteria for every task
- distinguishes task verification from overall validation
- is tight enough to guide an agent but not so overfitted that it becomes brittle
- can actually be used as the execution contract for the work, not just as a planning artifact
- is easy to refine after user feedback or implementation discoveries

## Good behavior patterns

### Good
- Name the exact FastAPI route to edit after inspecting the app.
- Point to the existing service module that new logic should mirror.
- Exclude tempting adjacent refactors that are not required.
- Include a smoke command the operator can run locally.
- Say `Open question:` when a dependency or interface is unknown.
- Split `add Teams auth` and `improve query ranking` into two specs if they are separate features.

### Bad
- `Update the backend as needed.`
- `Modify relevant files.`
- `Make sure it works.`
- inventing a current state summary without inspection
- expanding a bugfix spec into a broader redesign
- bundling multiple independent features into one spec just because they came in one user message

## If the request is underspecified

Do the best grounded version possible:
- write the spec with explicit assumptions and open questions
- keep tasks bounded to what is actually known
- avoid pretending unknown decisions are settled

## Trigger examples

Use this skill for prompts like:
- `Write a feature spec for adding Teams auth to the gateway and save it under docs/specs.`
- `Turn these three requested features into separate AI specs with tasks and validation.`
- `I need a scoped implementation brief with must / must not / out of scope for this feature.`
- `Draft a spec for this bugfix and point to the likely files and verification steps.`
- `Split this request into multiple feature specs instead of one big plan.`

Do not prefer this skill when the real ask is:
- `Now execute the specs and work through the tasks.`
- `Use the spec as the control doc while implementing and then review before commit.`

Those broader lifecycle requests belong to `spec-driven-development`.

## Optional ending

If useful, add a short `Notes for executor` subsection after `Validation` with execution cautions or sequencing notes — but only when it materially helps the implementing agent.
