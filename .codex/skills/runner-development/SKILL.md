---
name: runner-development
description: Use when implementing or reviewing TTFHW runner changes involving RunSpec consumption, sandbox executors, repository checkout, verification steps, raw logs, artifacts, cleanup, or step result schemas.
---

# Runner Development

## Workflow

1. Read `AGENTS.md` and `specs/architecture-boundary.md`.
2. Read `specs/workflows/ai-development-workflow.md` and `specs/foundations/quality-gates.md`.
3. Confirm the step output contract in the architecture data contract.
4. Design executor behavior before step implementation.
5. Keep target repository execution sandboxed.
6. Make cleanup idempotent.
7. Add tests or dry-run fixtures for new execution paths.
8. Run `pre-commit run --all-files`.

## Design Rules

- `RunSpec` is the input contract; do not read hidden global config.
- Step outputs must be factual and schema-versioned.
- Large logs must be artifact references.
- Execution code should support dry-run or fixture-based validation.
- Remote execution must avoid shell-injection-prone string assembly.

## Review Checklist

- Is untrusted code isolated?
- Are secrets excluded from logs and artifacts?
- Does cleanup run on success, failure, timeout, and cancellation?
- Can this be tested without a live target repository where possible?
