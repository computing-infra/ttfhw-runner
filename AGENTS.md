# AI Agent Instructions

This repository owns TTFHW verification execution.

Architecture authority: https://github.com/computing-infra/TTFHW

## Read First

Before editing, read:

1. `specs/README.md`
2. `specs/architecture-boundary.md`
3. `specs/workflows/ai-development-workflow.md`
4. `specs/foundations/quality-gates.md`
5. `specs/governance/source-of-truth.md`
6. `../TTFHW/docs/architecture/data-contract.md` when available locally
7. `../TTFHW/docs/architecture/implementation-consistency.md` before changing architecture assumptions

## Ownership

Owns:

- repository checkout
- sandbox setup
- local Docker, remote SSH, and future Kubernetes executors
- verification step execution
- raw step results
- raw logs and artifact references
- cleanup of temporary resources

Does not own:

- authoritative job/run state
- long-term report normalization
- dashboard rendering
- API authentication

## AI Delivery Rules

- Treat target repositories as untrusted code.
- Prefer sandboxed execution by default.
- Keep step outputs factual; do not encode dashboard presentation decisions.
- Never write directly into dashboard source or data archive latest pointers.
- Emit artifact references for large logs.
- Ensure cleanup paths are explicit and testable.
- If implementation changes platform architecture, repository boundaries,
  contracts, deployment, sandboxing, or security assumptions, update
  `computing-infra/TTFHW` architecture docs or ADRs in the same change set or a
  linked prerequisite.

## Local Checks

```bash
pre-commit run --all-files
```

When runner code exists, add tests for executor behavior and dry-run flows.

## Evidence

Use `../TTFHW/docs/ai-templates/pr-self-check.md` for author self-checks and
`../TTFHW/docs/ai-templates/review-report.md` for independent review reports
when available locally.
