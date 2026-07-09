# Runner Migration

This repository migrates prototype verification execution into an independent
TTFHW runner.

Architecture authority: `computing-infra/TTFHW`.

## Source Areas

Prototype source repository: `kerer-ai/ttfhw-verify-batch`.

Relevant areas:

- `batch-verify.py`
- `.claude/skills/*`
- `requirements/`
- `check-progress.sh`
- runtime directories such as `repos/`, `work/`, and `.cache/`

## Target Responsibilities

The runner owns:

- repository checkout
- sandbox setup and cleanup
- local Docker, remote SSH, and future Kubernetes executors
- verification step execution
- raw step results
- raw logs and artifact references
- timeout, cancellation, and redaction behavior at execution boundaries

It does not own:

- authoritative job scheduling
- control-plane database state
- normalized report archive
- dashboard rendering
- global product pass/fail policy outside factual step results

## Rewrite Strategy

Do not preserve the prototype batch script as the platform entrypoint. Rewrite
execution around an explicit `RunSpec` input and schema-versioned step outputs.

Migration approach:

1. Extract verification step intent from prototype scripts and skills.
2. Define a CLI that accepts `RunSpec`.
3. Implement dry-run execution before real executor integration.
4. Add sandbox cleanup, timeout, and log redaction tests.
5. Emit factual `StepResult` payloads and artifact references.

## Prototype Behavior To Preserve

- repository checkout and preparation
- document scan, static check, build, test, and sample verification intent
- progress and failure evidence
- artifact/log collection

## Prototype Behavior To Drop

- hidden global assumptions from prototype filesystem layout
- runner mutation of dashboard data or latest pointers
- runner mutation of control-plane state except through documented protocol
- embedding large logs directly in JSON reports
- unredacted local paths, credentials, or private network details in outputs

## Contract Dependencies

Reads:

- `RunSpec`

Writes:

- `StepResult`
- artifact references
- optional runner event/status payloads through documented protocol

All outputs must include `schema_version`.

## Migration Milestones

### M1: Runner CLI And Contracts

- define CLI interface
- parse and validate `RunSpec`
- add dry-run mode

Exit criteria:

- invalid `RunSpec` is rejected
- dry-run emits valid step result fixtures

### M2: Step Modules

- port verification behavior into explicit step modules
- keep command construction testable
- add fixture outputs for success, failure, timeout, and skipped states

Exit criteria:

- step outputs validate against data-pipeline schemas

### M3: Executor Layer

- add local Docker executor first
- add remote SSH only if still required by architecture
- define cleanup and timeout behavior

Exit criteria:

- untrusted target code is sandboxed
- cleanup runs on success, failure, and timeout

### M4: Artifact Handling

- write logs and large outputs as artifacts
- emit checksummed artifact references
- redact publishable metadata

Exit criteria:

- no large raw logs are embedded in public JSON payloads

## Acceptance Criteria

- a single repository can be verified from `RunSpec`
- runner emits schema-versioned factual outputs
- runner does not own scheduling or dashboard state
- architecture docs and implementation are synchronized
