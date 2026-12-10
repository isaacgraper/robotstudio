# Architecture decision records

An ADR records one decision that binds future work: what was decided, why, and what it costs.
Write one when a choice is hard to reverse, affects more than one module, or would otherwise be
re-argued later. Small, local choices stay in the spec or the PR.

## Process

1. Copy [0000-template.md](0000-template.md) to `NNNN-short-title.md`, using the next free number.
2. Open it as `Proposed` in the same PR as the change that needs it, or in its own PR.
3. It becomes `Accepted` when the PR merges.
4. ADRs are never edited after acceptance except for status. To change a decision, write a new
   ADR and set the old one to `Superseded by NNNN`.

Statuses: `Proposed`, `Accepted`, `Deprecated`, `Superseded by NNNN`.

## Index

| ADR | Title | Status |
|-----|-------|--------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | Accepted |
| [0002](0002-github-flow.md) | GitHub Flow with atomic Conventional Commits | Accepted |
| [0003](0003-robot-source-of-truth.md) | `.robot` files are the source of truth | Accepted |
| [0004](0004-secrets-outside-repo.md) | Secrets stay outside the repository and the workspace | Proposed |
