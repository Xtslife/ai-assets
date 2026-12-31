# Roles

## Default roles

| Role | Purpose | Required output |
| --- | --- | --- |
| Independent analyst | Analyze the task from the main objective | Facts, judgments, evidence, counterexamples, confidence |
| Challenger | Test the strongest option or claim | Steelman, hidden assumptions, failure modes, conditions |
| Domain reviewer | Check a named business or technical domain | Domain constraints, omissions, controls, verification |
| Evidence auditor | Classify important claims | Claim status, source, strength, consequence, validation |
| Synthesizer | Form the final report | Comparison, result state, disagreement, actions |

## Role selection

- Low risk can use one agent with the independent analyst, challenger, and synthesizer sections simulated in order.
- Medium risk should use independent analyst, challenger, and synthesizer.
- High risk should add at least one domain reviewer and an evidence auditor.
- Add a security, data, operations, testing, or business reviewer when that domain can block the result.
- Avoid adding roles that cannot access different evidence or provide a distinct decision criterion.

## Independence

The first round should provide each role with the same task brief and source list. Do not show first-round conclusions to other roles until cross-review begins. If the platform cannot provide independent runs, simulate the sections separately and state that limitation.

## Discussion behavior

- The challenger must acknowledge the strongest valid benefit before raising objections.
- The domain reviewer must distinguish a domain requirement from a preference.
- The evidence auditor must not replace a missing source with confidence language.
- The synthesizer must preserve material minority views.

