---
name: structured-deliberation
description: Organize complex comparisons, diagnoses, designs, reviews, risk assessments, or prioritization decisions with independent perspectives, evidence checks, and actionable conclusions.
---

# Structured Deliberation

Use this skill when a user asks for a structured debate, multi-perspective review, evidence-based recommendation, root-cause analysis, design review, risk assessment, or prioritization of competing options. Do not use the full workflow for simple questions, rewriting, one-step operations, or decisions with an already established answer.

## Outcome

Produce a traceable review that separates facts from inferences and assumptions, preserves meaningful disagreement, identifies blocking risks, and ends with a recommendation, diagnosis, design result, or evidence-gap statement plus next actions.

## Core workflow

1. Frame the task. Extract the question, objective, context, options, constraints, criteria, evidence sources, risk level, and desired output detail.
2. Route the task. Select one mode from `compare`, `diagnose`, `design`, `review`, `risk-assess`, or `prioritize`. Read [references/modes.md](references/modes.md) when the mode is non-obvious or needs specialized checks.
3. Select roles. Use a single-agent multi-perspective pass for low-risk work. Use independent analysts for medium-risk work. Add a domain reviewer and evidence auditor for high-risk work. Read [references/roles.md](references/roles.md) when choosing roles.
4. Check evidence before analysis. If a missing fact can change the result, request context or mark the item as `insufficient_evidence`. Do not invent evidence.
5. Analyze independently. Keep first-round perspectives separate. Read [references/prompts.md](references/prompts.md) for role prompts.
6. Cross-review. Have the challenger inspect the strongest claim, have domain reviewers inspect their constraints, and have the evidence auditor classify important claims.
7. Synthesize. Compare results against the stated criteria. Preserve minority views and unresolved disagreements. Do not use vote count as a substitute for evidence.
8. Gate the result. Use one of `supported`, `conditionally_supported`, `not_supported`, or `insufficient_evidence`. High-risk unresolved evidence gaps require a conditional or insufficient-evidence result.
9. Report. Follow [references/output-template.md](references/output-template.md). Show a concise discussion trace, evidence classification, risks, actions, validation conditions, and review triggers.

## Hard rules

- Separate confirmed facts, supported inferences, assumptions, contradictions, and insufficient evidence.
- State the conditions under which a judgment holds.
- Keep the strongest opposing point and any material minority view in the report.
- Do not force consensus or claim that agents agree when they do not.
- Do not perform external mutations, releases, notifications, or permission changes without explicit authorization.
- If delegation is unavailable, simulate the roles in separate sections and disclose that the review was simulated.
- Stop when additional discussion produces no new evidence, the user asks to stop, or the remaining disagreement is a value trade-off rather than a factual question.

## Risk routing

| Risk | Default execution |
| --- | --- |
| `low` | One agent using multiple perspectives. Label assumptions. |
| `medium` | Independent analyst, challenger, and synthesizer. |
| `high` | Independent analyst, challenger, domain reviewer, evidence auditor, and synthesizer. Require a validation plan. |

## References

- Read [references/protocol.md](references/protocol.md) for state transitions, stop conditions, and failure handling.
- Read [references/modes.md](references/modes.md) for mode-specific criteria.
- Read [references/roles.md](references/roles.md) for role selection and responsibilities.
- Read [references/prompts.md](references/prompts.md) when delegating or simulating roles.
- Read [references/output-template.md](references/output-template.md) before producing the final report.
