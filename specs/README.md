# Runner Specs

The runner executes TTFHW verification work from immutable `RunSpec` inputs.

## Scope

Primary capabilities:

- parse `RunSpec`
- clone target repository
- prepare execution environment
- run document scan, static check, build, test, and sample steps
- collect logs and artifacts
- emit step result JSON
- clean up sandboxes

## Non-Goals

- scheduling jobs
- storing authoritative service state
- normalizing final dashboard reports
- publishing dashboard pages

## Expected Future Specs

- `run-spec-consumption.md`
- `executor-contract.md`
- `step-output-contract.md`
- `sandbox-security.md`

## Required Workflow Specs

- `workflows/ai-development-workflow.md`
- `foundations/quality-gates.md`
- `governance/source-of-truth.md`
