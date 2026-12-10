# 0002. GitHub Flow with atomic Conventional Commits

- Status: Accepted
- Date: 2026-12-10

## Context

The repository had a `dev` branch alongside `main`, which drifted and doubled the merge work.
The team is small and ships continuously.

## Decision

We will use GitHub Flow. `main` is the only long-lived branch. Every change, feature or plan gets
its own branch from an up-to-date `main`, prefixed `add/`, `fix/` or `chore/`. Commits are
atomic and follow Conventional Commits. When the work is done, a pull request goes directly
against `main`. CI runs on pushes and pull requests to `main` only.

## Alternatives considered

- Git Flow (`dev`, release branches): overhead without a release train that needs it.
- Trunk-based commits straight to `main`: no review gate.

## Consequences

- `main` must stay releasable; CI is the gate.
- Release tags are cut from `main` (see `publish.yml`).
