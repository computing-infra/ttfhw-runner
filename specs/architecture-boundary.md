# Architecture Boundary

## Inbound Interfaces

- Receives immutable `RunSpec` from control plane or local CLI.
- Reads target repository URL/ref.
- Reads execution profile.

## Outbound Interfaces

- Writes raw step result JSON.
- Writes artifact references.
- Reports status/events to control plane when configured.

## Data Ownership

Authoritative:

- execution facts
- command exit codes
- step logs
- sandbox metadata

Not authoritative:

- job scheduling state
- normalized report status
- dashboard summary indexes
- historical archive policy

## Boundary Tests

A change violates this boundary if it:

- mutates control-plane database directly
- changes dashboard source files
- decides global product pass/fail rules outside step facts
- stores credentials in output artifacts
- assumes one fixed target repository list

## Boundary Change Rule

Do not silently redefine this boundary in implementation code. If Runner needs
to own new platform responsibilities or trust assumptions, update
`computing-infra/TTFHW` architecture docs or add an ADR before merging the
implementation.
