# Routing rubric

Use this rubric to choose the lowest capability tier and reasoning effort likely to pass a step's quality gate. Prefer transparent reasons over a single opaque score.

## Assessment dimensions

| Dimension | Low | Medium | High |
|---|---|---|---|
| Evidence burden | No search or one known source | Several sources or ordinary synthesis | Broad search, citation verification, conflicting evidence, candidate selection |
| Method judgment | Method and parameters fixed | Choose among familiar methods | Ambiguous design, novel method choice, causal or high-stakes inference |
| Context volume | One small input | Several files or moderate tables | Large codebase, long corpus, many linked artifacts |
| Tool iteration | Deterministic one-pass operation | Several tools or diagnostics | Open-ended search, repeated experiments, complex recovery |
| Failure consequence | Easy to notice and reverse | Material rework | Safety, legal, medical, financial, security, publication, or irreversible impact |
| Verification ambiguity | Exact comparison available | Multiple checks needed | No single ground truth; expert synthesis or judgment required |

## Hard floors

Apply these before the general tier rules:

- Route systematic evidence synthesis, citation-sensitive candidate selection, complex architecture, deep debugging, and high-stakes judgment to `high-capability` unless the scope is tightly constrained and independently verifiable.
- Route statistical method selection and execution to at least `balanced`. Use `high-capability` when design ambiguity, causal claims, unusual data structure, or serious consequences are present.
- Route deterministic transformations, fixed-format exports, and mechanical plots to `economy` only when inputs and specifications are complete.
- Do not assume that "make a figure" is low demand. Data cleaning, effect-measure interpretation, journal-grade multi-panel design, or uncertain visual semantics raise it to `balanced` or higher.
- Raise the tier when a step must reconcile conflicting evidence or make an exclusion decision that materially changes downstream work.

## General tier rules

Use these as defaults, then apply judgment:

- `economy`: all dimensions low, or one medium dimension with a strong deterministic quality check.
- `balanced`: two or more medium dimensions, familiar analysis with method choice, or moderate tool orchestration.
- `high-capability`: two or more high dimensions, one high plus several medium dimensions, or any hard-floor condition requiring it.

Do not average away a high failure consequence or an ambiguous evidence burden.

## Reasoning effort

Choose model capability and reasoning effort separately:

| Situation | Default effort |
|---|---|
| Mechanical transformation with exact validation | low |
| Familiar analysis with some judgment | medium |
| Method selection, evidence synthesis, or multi-step debugging | high |
| Exceptional ambiguity or high-stakes synthesis | xhigh when supported |

Prefer increasing reasoning effort before increasing model tier when the current model has adequate capability and the problem is mainly deliberation depth. Prefer increasing model tier when the failure shows missing capability, weak instruction following, or inability to integrate the required context.

## Model resolution

Resolve concrete model IDs from the current host at planning time. Treat this mapping as an example, not a permanent catalog:

| Logical tier | Preferred current-host family | Common fallback family |
|---|---|---|
| `high-capability` | `gpt-5.6-sol` | `gpt-5.5` |
| `balanced` | `gpt-5.6-terra` | `gpt-5.4` |
| `economy` | `gpt-5.6-luna` | `gpt-5.4-mini` |

Before proposing a concrete ID:

1. Verify that the current task-creation or model-selection capability lists it.
2. Verify that the requested reasoning effort is supported.
3. Preserve an explicit user choice when available.
4. Fall back to the logical tier when availability cannot be verified.

Never silently substitute a concrete model after approval. If the approved model becomes unavailable, present the nearest verified option and request a delta approval.

## Escalation decision

Allow at most one automatic escalation per step only when the approved checklist explicitly permits it.

Escalate for:

- repeated failure of the stated quality gate with adequate inputs;
- reasoning that omits material dependencies or contradicts verified evidence;
- inability to complete the approved task within the model's supported capability.

Do not escalate for:

- missing files, variables, definitions, credentials, or access;
- package, network, path, quota, or permission failures;
- null results, sparse evidence, or contradictory findings that are scientifically valid;
- a user preference change or expanded scope.

## Cost controls

- Reuse verified artifacts rather than upstream transcripts.
- Pass only fields required by the next step.
- Keep discovery and execution separate so the user can delete unnecessary steps before cost is incurred.
- Prefer parallel execution only when it does not duplicate searches or context loading.
- Record whether an escalation improved the quality gate; use repeated runs to refine future routing.
