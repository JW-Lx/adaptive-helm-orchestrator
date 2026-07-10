---
name: adaptive-helm-orchestrator
description: Split complex multi-step requests into dependency-aware execution plans, assign each step a logical capability tier, available model, reasoning effort, minimal context handoff, quality gate, and escalation rule, require explicit user approval, then execute approved steps in separate Codex tasks when supported. Use when users want to minimize expected model cost subject to a quality floor, route heterogeneous subtasks to Sol/Terra/Luna or high/balanced/economy models, review an execution checklist before work begins, or invoke $adaptive-helm-orchestrator.
---

# Adaptive Helm Orchestrator

Allocate the least expensive model and reasoning effort likely to satisfy each step's quality gate. Treat model routing as a two-phase approval workflow, not as an invisible optimization.

## Non-negotiable contract

1. Start every new request in Phase I.
2. During Phase I, use only the read-only inspection needed to estimate the work. Do not perform the substantive analysis, create worker tasks, edit user artifacts, or take external actions.
3. Present a versioned execution checklist and stop for explicit approval.
4. Enter Phase II only after the user explicitly confirms the checklist or confirms a revised checklist.
5. Treat approval as authorization only for the listed steps, model choices, reasoning efforts, environments, and escalation policy.

## Phase I: decompose and propose

### 1. Normalize the request

- Restate the overall objective in one sentence.
- List material assumptions and missing inputs.
- Separate requested deliverables from supporting work.

### 2. Build the smallest useful dependency plan

- Split only where steps have different capabilities, dependencies, context needs, outputs, or quality gates.
- Avoid fragmenting a simple task merely to assign cheaper models.
- Mark each step as sequential or parallelizable.
- Give every step one independently reviewable deliverable.

### 3. Assess resource demand

Read [routing-rubric.md](references/routing-rubric.md). Rate evidence burden, method judgment, context volume, tool iteration, failure consequence, and verification ambiguity as low, medium, or high. Apply the hard floors before calculating the overall tier.

Select separately:

- capability tier: `high-capability`, `balanced`, or `economy`;
- reasoning effort: the lowest supported effort likely to pass the quality gate.

### 4. Resolve available models

- Inspect the current host's callable model list or model configuration before naming a model.
- Map logical tiers to currently available models. Do not invent or assume access to a model.
- Prefer a user-named model when it is available and compatible with the step.
- If model discovery is unavailable, retain logical tiers and label concrete model IDs as unresolved.
- Do not browse for a newer model merely to plan a routine task when the current host already exposes its supported choices.

### 5. Define context and quality budgets

For each step, specify:

- exact inputs and predecessor artifacts;
- what context must not be passed;
- output artifact or response;
- quality gate;
- allowed verification;
- relative cost class;
- proposed escalation behavior.

### 6. Present the execution checklist

Read [execution-contract.md](references/execution-contract.md) and use its checklist format. Include the normalized command, dependency order, assumptions, per-step routing, quality gates, and confirmation syntax.

State clearly that confirmation authorizes creation of the listed independent Codex tasks with the approved model and reasoning overrides. Then stop. Do not begin Phase II in the same response that first presents or revises the checklist.

## Approval gate

Accept approval only when the user clearly confirms the checklist version, for example:

```text
确认执行清单 AH-20260710-01，按拟定模型执行，允许因能力不足最多升级一次。
```

Treat partial edits as a request to issue a new checklist version. Recalculate downstream routing when an edit changes dependencies, inputs, quality gates, or expected outputs. Wait again after revision.

Do not treat thanks, silence, or a general expression of interest as approval.

## Phase II: execute the approved plan

### 1. Freeze the contract

- Repeat the approved plan ID and any approved modifications.
- Preserve the user's explicit model selections.
- Do not add steps or expand scope without a revised approval gate.

### 2. Create isolated worker tasks

- Use separate Codex tasks for steps with different model tiers or materially different contexts when the current environment supports model-specific task creation.
- For project work, identify the saved project before creating a local or worktree task.
- Start independent steps in parallel only when their inputs do not depend on each other.
- Start dependent steps only after predecessor outputs pass their quality gates.
- If model-specific task creation is unavailable, do not claim automatic routing. Provide exact per-step handoff prompts and the resolved model choices for manual or CLI execution.

Each worker prompt must contain only:

1. the approved step objective;
2. required input artifacts or a concise handoff summary;
3. the expected deliverable and destination;
4. the quality gate;
5. the approved scope and exclusions;
6. the required completion report.

### 3. Enforce the context firewall

- Pass artifact paths and concise structured summaries instead of full upstream transcripts.
- Do not pass literature corpora to a plotting step when a verified result table is sufficient.
- Do not pass exploratory analysis history when the selected method and clean inputs are sufficient.
- Preserve provenance links so downstream work can be audited without reloading all context.

### 4. Validate and classify failures

Check each output against its quality gate before starting dependent work. Classify a failure as:

- `capability`: incomplete reasoning or quality failure despite adequate inputs;
- `missing-input`: unavailable data, definitions, permissions, or source material;
- `tooling`: environment, package, network, path, or permission failure;
- `valid-negative`: weak, null, conflicting, or sparse evidence that is itself the result.

Escalate model tier or reasoning effort only for `capability` failures and only within the approved escalation policy. Never upgrade a model to conceal missing inputs, tooling problems, or valid negative findings.

### 5. Merge and report

- Summarize each completed step and its quality-gate result.
- Link or name the produced artifacts.
- Record any approved escalation and its cause.
- State unresolved limitations without strengthening the conclusion.
- Deliver the final integrated result in the user's requested format.

## Cost discipline

- Optimize expected total cost under the stated quality floor, not raw token count in isolation.
- Use the cheapest tier likely to pass on the first attempt.
- Avoid an extra model call solely to classify a request when the active planner can classify it reliably.
- Keep output instructions concise and cap unnecessary elaboration.
- Prefer one controlled escalation over repeated retries or tier oscillation.
- Treat exact price and token estimates as unavailable unless current usage telemetry is actually exposed.

## Resources

- Read [routing-rubric.md](references/routing-rubric.md) for tier selection and current-host mapping rules.
- Read [execution-contract.md](references/execution-contract.md) for checklist, approval, handoff, and completion formats.
