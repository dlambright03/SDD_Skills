# SDD Skills

A small skill pack for running **spec-driven development (SDD)** with AI agents.

This repository bundles four complementary skills that work together across the full lifecycle of agent-assisted implementation:

1. **`ai-spec-writer`** — writes and refines feature-level AI specs
2. **`spec-driven-development`** — governs the end-to-end spec workflow
3. **`spec-task-executor`** — executes approved specs task-by-task
4. **`subagent-driven-development`** — scales implementation with fresh subagents and review loops

The goal is to make AI-assisted coding more deterministic, reviewable, and reusable by treating specs as execution contracts instead of loose planning notes.

## Repository structure

```text
README.md
examples/
└── ... example docs/design and docs/specs layouts
skills/
├── ai-spec-writer/
│   ├── SKILL.md
│   ├── references/
│   └── templates/
├── spec-driven-development/
│   ├── SKILL.md
│   └── templates/
├── spec-task-executor/
│   └── SKILL.md
└── subagent-driven-development/
    └── SKILL.md
```

Only `skills/` contains the reusable skill definitions. The `examples/` directory contains illustrative spec and design artifacts that show how these skills can be used in practice.

## Included skills

### 1. `ai-spec-writer`
Creates **feature-level AI specs** that define:
- what should be built
- why it matters
- scope boundaries
- current-state context
- relevant files
- existing patterns to follow
- task breakdowns with verification steps
- overall validation criteria

Use this when you need a clean, execution-ready spec artifact.

Included extras:
- `templates/ai-spec-template.md`
- `templates/feature-spec-set-template.md`
- `references/multi-feature-example.md`

### 2. `spec-driven-development`
Defines the broader **SDD lifecycle** around those specs:
- identify and split features
- create or refine specs
- create/update shared design docs
- execute against approved specs
- review implementation against the specs
- iterate and commit only after validation passes

Use this when you want the **full workflow**, not just a spec document.

Included extras:
- `templates/design-index-template.md`
- `templates/architecture-design-template.md`
- `templates/sequence-design-template.md`
- `templates/implementation-considerations-template.md`

### 3. `spec-task-executor`
Implements work from an **already-approved feature spec**.

It focuses on:
- treating the spec as the source of truth
- executing one task at a time
- verifying each task before moving on
- surfacing mismatches between the spec and the real codebase
- keeping implementation inside agreed scope

Use this when the spec already exists and execution is the main need.

### 4. `subagent-driven-development`
Executes implementation plans with **fresh subagents per task** plus **two-stage review**:
1. spec compliance review
2. code quality review

Use this when you want to scale implementation across independent tasks while keeping review discipline high.

## How the skills fit together

A common flow looks like this:

```text
Idea / request
  ↓
ai-spec-writer
  ↓
spec-driven-development
  ↓
spec-task-executor
  ↓
subagent-driven-development (optional scaling path)
```

More concretely:
- Use **`ai-spec-writer`** to draft one spec per feature.
- Use **`spec-driven-development`** to refine, approve, execute, review, and iterate.
- Use **`spec-task-executor`** when you already have an approved spec and want disciplined implementation.
- Use **`subagent-driven-development`** when you want plan-driven execution with isolated worker agents and structured review loops.

## Core conventions embodied by these skills

These skills assume a few working conventions:

- **One feature = one spec**
- Multi-feature requests should usually be split into **multiple feature-level specs**
- Specs should live in `docs/specs/`
- Shared architecture/sequence/implementation docs should live in `docs/design/`
- Specs should include explicit status tracking and task-level verification
- Implementation should stay bounded to the approved spec unless the spec is updated

## Examples

The `examples/` directory shows what the output of these skills can look like in a project.

Included examples:
- `examples/single-feature/` — one feature spec plus supporting design docs
- `examples/multi-feature/` — a split spec set showing how a broader request becomes multiple feature-level specs

These are meant to demonstrate structure and style, not to lock you into a single domain or stack.

## Who this is for

This repo is useful if you want AI agents to:
- stop guessing about scope
- work from explicit requirements instead of vague prompts
- produce feature-scoped specs before coding
- review implementation against those specs
- scale through subagents without losing control of quality

## Using these skills

How you load or install these skills depends on your agent framework.

In general, each skill directory is self-contained and centered around a `SKILL.md` file. If your framework supports skill folders, copy the desired folders from `skills/` into your local skill directory and load them by name.

For example, you might copy:
- `skills/ai-spec-writer`
- `skills/spec-driven-development`
- `skills/spec-task-executor`
- `skills/subagent-driven-development`

## Suggested adoption order

If you are starting from scratch, use them in this order:

1. Start with **`ai-spec-writer`** to standardize spec quality
2. Add **`spec-driven-development`** to make specs the control document for implementation
3. Add **`spec-task-executor`** for bounded task-by-task execution
4. Add **`subagent-driven-development`** when you want reviewed multi-agent execution

## Why this repo exists

Most AI coding workflows break down because the agent is asked to jump straight from a rough request to code. This skill pack adds structure between intent and implementation:

- product/design intent becomes a feature spec
- the feature spec becomes the execution contract
- implementation is reviewed against the contract
- scaling to multiple agents keeps the same discipline

That makes AI-assisted development more repeatable, inspectable, and easier to trust.

## License

This repo currently contains no standalone license file. Add one if you want to publish or share the skills under explicit terms.
