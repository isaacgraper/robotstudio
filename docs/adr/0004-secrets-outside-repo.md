# 0004. Secrets stay outside the repository and the workspace

- Status: Proposed
- Date: 2026-12-10
- Requirements: GH-1, TM-4, SEC-4

## Context

The MVP connects Robotstudio to GitHub, Jira and Xray, each with a token. The workspace
directory may itself be a Git repository that users commit and push, so anything written there
can leak.

## Decision

We will never write a secret to the repository, the workspace directory, `canvas.json`, run
output or exports. Secrets resolve in this order:

1. An environment variable named per integration (for example `ROBOTSTUDIO_GITHUB_TOKEN`). This
   is the path for CI and Docker.
2. The OS keyring, through the optional `keyring` package, under the service name
   `robotstudio`. This is the path for local desktop use.

Non-secret connection settings (host, owner, repository, default branch) live in
`<workspace>/.robotstudio/integrations.json`. API responses report only whether a secret is set
and where it came from, never its value. Logs and redacted bundles mask it.

## Alternatives considered

- A `.env` file in the workspace: easy to commit by mistake.
- Encrypted file in the workspace: key management with no real gain over the keyring.

## Consequences

- Headless and container setups need the environment variable; the UI says so when no keyring
  is available.
- `keyring` becomes an optional extra in `pyproject.toml`.
- Every new integration reuses one secrets module instead of its own storage.
