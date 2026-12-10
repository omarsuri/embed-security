# Existing-code security review

Scope and revision/digests: <reviewed paths and source identity>
Stack and trust boundaries: <actors, untrusted inputs, protected resources>
Coverage and exclusions: <entry points inspected; unreviewed areas>

## Prioritized substantiated findings

| ID | Weakness and location | Severity | Confidence | Evidence state/method | Suggested fix |
| --- | --- | --- | --- | --- | --- |
| W-01 | <path:line and symbol> | <Critical/High/Medium/Low> | <High/Medium/Low> | <SUBSTANTIATED; static trace/runtime reproduction> | <focused change> |

### W-01 — <title>

- Preconditions and impact: <attacker control and boundary crossed>
- Evidence: <caller → input → controls → sink; exact source locations>
- Reproduction: <bounded local check and observed outcome, or explicitly not run>
- Proposed remediation: <code-level recommendation; untested unless executed>
- Regression checks: <denied attack case and valid-operation control>
- Fix status: <PROPOSED / APPLIED BUT UNVERIFIED / VERIFIED FOR TESTED CHECKS>

## Leads requiring validation

<Candidate, missing evidence and next check; do not count as substantiated>

## Dismissed leads and effective controls

<Important refutations, scope and evidence>

## Verification and limits

| Tool/check | Command/scope | Outcome | Evidence method |
| --- | --- | --- | --- |
| <name> | <exact command or inspected path> | <exit/counts/findings or NOT RUN + reason> | <runtime/static/scanner> |

Application files changed: <none for review-only; list if fixes authorized>
Remaining uncertainty: <unreviewed paths, environment/policy gaps, validation limits>
