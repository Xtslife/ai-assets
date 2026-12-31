# Modes

Choose one primary mode. A task can have a secondary mode, such as `review` followed by `risk-assess`, when that combination is explicit in the report.

## compare

Use for competing options, vendors, architectures, tools, or approaches.

Check:

- Benefits and costs
- Fit with constraints
- Reversibility and migration cost
- Operational and long-term maintenance impact
- Failure modes and replacement options

Output a comparison matrix, recommendation, conditions, and rejected alternatives.

## diagnose

Use for incidents, defects, slowdowns, process failures, or unexpected behavior.

Check:

- Observed symptoms and affected scope
- Candidate causes and causal evidence
- Competing explanations
- Reproduction or falsification steps
- Immediate containment and durable remediation

Do not call a hypothesis a root cause until the validation evidence supports it.

## design

Use for systems, processes, features, policies, or operating models.

Check:

- Actors and responsibilities
- Inputs, states, branches, outputs, and failure paths
- Boundaries and dependencies
- Security, data, operational, and migration constraints
- Acceptance conditions and future evolution

If the process is central to the request, include a flow or state representation in the report.

## review

Use for code, documents, architecture, release plans, or test plans.

Check:

- Correctness and consistency
- Missing cases and unhandled branches
- Conflicts with requirements or existing behavior
- Security, reliability, and operability
- Evidence that the proposed result can be verified

Report findings by severity and include the affected location when available.

## risk-assess

Use for threats, migrations, releases, integrations, or high-impact changes.

Check:

- Risk cause and affected asset
- Likelihood and impact
- Existing controls
- Residual risk
- Mitigation, owner, validation, and trigger to stop or roll back

High-risk assessments require an explicit validation or monitoring plan.

## prioritize

Use for requirements, defects, initiatives, or remediation items.

Check:

- User or business value
- Urgency and risk reduction
- Dependencies and effort
- Reversibility and cost of delay
- Evidence quality

Do not create false precision. Explain the scoring criteria and confidence.

