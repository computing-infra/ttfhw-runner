# AI Development Workflow

Follow the platform workflow in `computing-infra/TTFHW/spec/workflows/ai-development-workflow.md`.

This repository adds runner-specific gates.

## Required Sequence

```text
intake
-> sandbox boundary check
-> RunSpec contract check
-> executor/step plan
-> implementation
-> dry-run or fixture validation
-> self-check
-> independent review
```

## Sandbox Boundary Check

Before editing, state how the change treats target repositories as untrusted
code.

Required for execution changes:

- executor type affected
- command construction strategy
- cleanup path
- timeout behavior
- secret redaction behavior
- architecture impact, including whether `TTFHW` docs or ADRs must be updated

If implementation requires changing the runner boundary, sandbox model, or
execution trust assumptions, stop broad implementation work and update
`computing-infra/TTFHW` architecture docs or ADRs before continuing.

## Contract Check

Runner input is `RunSpec`. Runner output is schema-versioned step result data.

Do not add hidden global assumptions that bypass `RunSpec`.

## Validation Evidence

Until code exists, provide spec-only evidence. Once code exists:

```bash
pre-commit run --all-files
pytest
```

Future gates:

- dry-run execution tests
- executor unit tests
- cleanup tests
- fixture-based step output validation

## Architecture Consistency

Implementation and architecture must agree before review. Changes to executor
strategy, sandboxing, RunSpec semantics, artifact handling, deployment model, or
security assumptions require a synchronized `TTFHW` architecture document or ADR.
