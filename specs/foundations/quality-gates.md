# Quality Gates

## Always Required

```bash
pre-commit run --all-files
```

## Required Once Code Exists

- RunSpec parsing tests
- executor tests
- step output schema tests
- cleanup behavior tests
- timeout and cancellation tests
- architecture consistency check for RunSpec, executor, sandbox, deployment, and trust-boundary changes
- Bandit scan for Python code
- Semgrep scan for Python and secrets
- ShellCheck for shell scripts
- Hadolint for Dockerfiles
- secret, private-key, sensitive-path, actionlint, and YAML lint checks

## Blockers

- untrusted target code runs without sandbox design
- shell command construction is injection-prone
- secrets can be printed into logs
- step outputs lack schema version
- cleanup is missing for failure or timeout
- runner mutates control-plane database directly
- implementation changes architecture assumptions without updating `TTFHW` docs or ADRs
- secrets, credentials, or private keys are committed
- Docker or shell scripts fail static safety checks
