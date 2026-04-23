---
name: spec-task-executor
description: "Execute implementation tasks from an approved feature-level AI spec while staying inside scope, following listed files and patterns, verifying each task, surfacing deviations, and handing results back for review. Use this when a spec already exists and the main need is disciplined task execution against that spec. If the user needs spec creation/refinement, use ai-spec-writer. If the user needs the full lifecycle from spec drafting through review and commit, use spec-driven-development."
---

# Spec Task Executor

Execute work from an already-approved feature-level AI spec.

This skill is for the implementation phase after a spec exists. It treats the spec as the execution contract and focuses on doing the tasks faithfully, verifying them, and surfacing any mismatch between the spec and reality.

## Relationship to other skills

Use `ai-spec-writer` when the spec still needs to be created or refined.

Use `spec-driven-development` when the user wants the full workflow:
- split features
- write/refine specs
- execute tasks
- review outcomes
- iterate and commit

Use this skill when the spec is already approved and the main job is to carry out the task list cleanly.

## Preconditions

Before using this skill, confirm that:
- a feature-level spec exists
- the spec is stored in the project under `docs/specs/` unless the user explicitly chose another location
- the spec has a usable task list
- files or code context are available if implementation is expected
- blocking open questions are either resolved or explicitly accepted as assumptions

If these conditions are not met, stop and switch to the correct upstream skill.

## Execution rules

- Treat the spec as the source of truth for scope.
- Execute one task at a time unless the spec explicitly allows safe parallelism.
- Update task status as work progresses.
- Update spec status when the feature moves between draft, active work, review, blocked, and complete states.
- Use the listed files and existing patterns as primary guidance.
- Verify each task before moving to the next one.
- Do not silently expand scope.
- If implementation reality differs from the spec, surface the difference immediately.
- If a hidden prerequisite appears, record it and route it back into the spec instead of burying it inside the implementation.

## Execution workflow

### 1) Locate and read the spec carefully

First look in the project's `docs/specs/` directory unless the user explicitly chose another location. By default, expect feature specs at `docs/specs/<feature-slug>.md` and any overview/spec-set file at `docs/specs/index.md`.

Extract and keep track of:
- the feature goal
- must / must not / out of scope rules
- current-state assumptions
- related design docs
- relevant files
- existing patterns to follow
- ordered tasks
- per-task verification
- overall validation

If any of these are missing and the gap blocks safe execution, stop and say so.

### 2) Inspect the real code or files

Before changing anything:
- verify that the listed files exist when expected
- inspect the current implementation paths
- compare the real codebase against the spec's current-state section
- identify any mismatch that changes execution approach

Do not blindly trust stale specs over real inspected code. When they diverge, report the divergence.

### 3) Execute task-by-task

For each task:
- restate the task goal briefly
- modify only the files needed for that task
- follow the existing patterns named in the spec or revealed by inspection
- keep changes bounded to the feature intent
- complete the listed verification for the task

### 4) Report deviations and discoveries

If something changes the plan, call it out explicitly:
- missing prerequisite
- incorrect file assumption
- conflicting pattern in the codebase
- hidden dependency
- broader impact than expected

Frame these as spec updates or review items, not as invisible implementation choices.

### 5) Finish with validation-ready status

At the end, summarize:
- tasks completed
- task verification results
- unresolved issues
- spec mismatches discovered
- whether the work is ready for broader validation/review

## Output guidance

When useful, structure execution updates like this:
- `Current task`
- `Files changed`
- `Verification`
- `Deviation from spec`
- `Next task`

At the end, provide:
- `Execution summary`
- `Completed tasks`
- `Verification summary`
- `Spec updates needed`
- `Ready for review`

## Good behavior patterns

### Good
- Notice that the spec listed the wrong service file and correct that before continuing.
- Stop when an open question would materially change architecture.
- Keep a fix inside the files and boundaries named by the spec unless a justified prerequisite appears.
- Verify each task instead of batching all verification at the end.

### Bad
- Treating the task list as optional.
- Doing adjacent cleanup without updating the spec.
- Ignoring a mismatch between the real codebase and the spec's current-state section.
- Declaring success without running the task-level verification.

## Trigger examples

Use this skill for prompts like:
- `Execute this approved feature spec task by task.`
- `Here is the spec — implement it without drifting scope.`
- `Run the tasks from this spec and tell me where the real code differs.`
- `Use the spec as the execution contract and verify each task.`

Do not prefer this skill when the real ask is:
- `Write a spec for this feature.`
- `Refine these feature specs with me.`
- `Take this from spec drafting all the way to review and commit.`

Those belong to `ai-spec-writer` or `spec-driven-development`.
