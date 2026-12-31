# Protocol

## State transitions

```text
INTAKE → FRAME_TASK → SELECT_MODE_AND_ROLES → EVIDENCE_GATE
  → INDEPENDENT_ANALYSIS → CROSS_REVIEW → EVIDENCE_AUDIT
  → SYNTHESIS → DECISION_GATE → REPORT → EXECUTE_OR_REVIEW
```

### Intake and framing

Extract the question, objective, context, options, constraints, criteria, evidence sources, risk level, and output detail. If the user has not specified a field, infer it only when the inference is safe. Otherwise record the missing field and ask for it when it can change the result.

### Evidence gate

Classify each important claim as one of the following:

| Label | Meaning |
| --- | --- |
| `confirmed` | Directly supported by source material, data, code, or a test |
| `supported_inference` | A reasonable conclusion derived from confirmed facts |
| `assumption` | A premise without enough evidence |
| `contradicted` | Conflicts with available evidence |
| `insufficient_evidence` | Cannot be assessed with the available material |

If a missing fact can change the recommendation, request context or downgrade the result. Do not fill the gap with a plausible statement.

### Independent analysis

First-round roles must work from the same task brief without seeing another role's conclusion. Each role should state its perspective, facts, assumptions, claims, counterexamples, confidence, and validation needs.

### Cross-review

The challenger steelmans the leading option before testing it. Domain reviewers inspect the constraints of their domain. The evidence auditor checks the claims that materially affect the result. Cross-review should focus on the strongest claims, not produce a line-by-line transcript.

### Synthesis and decision gate

Compare options or findings using the stated criteria. A vote can summarize alignment, but it cannot override contradictory evidence or a required safety gate. Use these result states:

- `supported` when evidence is sufficient and no blocking risk remains.
- `conditionally_supported` when the direction is reasonable after explicit gates or validation actions.
- `not_supported` when evidence weighs against the proposal or diagnosis.
- `insufficient_evidence` when a material fact is unresolved.

## Stop conditions

Stop the review when one of these is true:

- New rounds are not producing new evidence or materially different options.
- All options have been compared against the criteria.
- Remaining disagreement is a value trade-off that evidence cannot resolve.
- The user requests a shorter or immediate result.
- The cost of another round exceeds the expected information gain.

## Failure handling

| Situation | Response |
| --- | --- |
| The task is ambiguous | State the ambiguity and ask only for information that can change the result. |
| Evidence is missing | Mark the gap and request material or create a validation action. |
| Roles repeat each other | Merge duplicate findings and add a missing perspective. |
| Roles disagree on a fact | Send the claim to evidence audit. Do not settle by vote. |
| Delegation is unavailable | Simulate roles in separate sections and disclose the limitation. |
| Discussion loops | Apply stop conditions and report unresolved uncertainty. |
| The user changes the objective | Re-enter `FRAME_TASK` and discard stale criteria. |

