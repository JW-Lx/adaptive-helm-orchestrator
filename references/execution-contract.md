# Execution contract

Use this format to make routing decisions reviewable and to prevent execution before approval.

## Plan identifier

Assign a short versioned identifier such as `AH-YYYYMMDD-01`. Increment the final number whenever the checklist changes.

## Phase I output

Present these sections in the user's language.

### Command summary

State the overall objective, deliverables, assumptions, missing inputs, and exclusions.

### Dependency order

Use a compact sequence such as:

```text
① Evidence review → ② Association analysis → ③ Forest plot
```

Show parallel branches only when they are truly independent.

### Execution checklist

| ID | Step | Depends on | Required inputs | Deliverable | Demand | Model | Effort | Why | Quality gate | Context handoff | Escalation |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ① | ... | None | ... | ... | High | verified model ID | high | ... | ... | ... | Ask / one level / none |

Use relative demand labels rather than invented currency estimates. Mark an unresolved concrete model as `logical-tier only`.

### Approval instructions

Offer concise response patterns:

```text
确认执行清单 AH-20260710-01，按拟定模型执行，不允许自动升级。
```

```text
确认执行清单 AH-20260710-01，允许能力不足时最多升级一次。
```

```text
修改 AH-20260710-01：②改为 Terra/high；③改为中等投入。请重新出清单。
```

Explain that confirmation authorizes the listed independent Codex tasks and their model/reasoning overrides. Stop after presenting or revising the checklist.

## Phase II worker handoff

Create a fresh handoff for each step:

```text
Plan: <plan-id>
Step: <id and title>
Objective: <one bounded objective>
Inputs: <artifact paths or concise structured summary>
Excluded context: <what must not be loaded>
Deliverable: <artifact or response and destination>
Quality gate: <observable checks>
Scope: <approved boundaries>
Completion report: status, artifact paths, gate result, limitations
```

Do not paste the full planning transcript into a worker task.

## State transitions

Use only these transitions:

```text
PLANNED → APPROVED → RUNNING → QUALITY_CHECK → COMPLETE
                                      ├→ NEEDS_INPUT
                                      ├→ TOOLING_BLOCKED
                                      └→ CAPABILITY_RETRY
```

- `NEEDS_INPUT`: request the missing material without upgrading.
- `TOOLING_BLOCKED`: diagnose or report the tool/environment issue without upgrading.
- `CAPABILITY_RETRY`: use the approved escalation once, then rerun the quality gate.

## Completion report

Report:

1. approved plan ID;
2. step-by-step status;
3. model and effort actually used;
4. produced artifact paths;
5. quality-gate results;
6. escalations and reasons;
7. unresolved limitations;
8. final integrated deliverable.

Do not claim exact token or monetary savings unless current telemetry supports the calculation.
