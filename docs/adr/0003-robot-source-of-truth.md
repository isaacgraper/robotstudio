# 0003. `.robot` files are the source of truth

- Status: Accepted
- Date: 2026-12-10
- Requirements: AST-2, AST-3, AST-4, UI-2, TM-5

## Context

The workspace stores `<stem>.canvas.json` as the source and regenerates `<stem>.robot` from it.
Users who edit `.robot` by hand, in an IDE or through a pull request, lose those edits, and
Robotstudio cannot open existing Robot Framework projects as they are. Integrations in the MVP
(Jira IDs through `[Tags]`, GitHub pull requests, CI runs) all operate on `.robot` files.

## Decision

We will make `.robot` files the source of truth. The canvas is a view: it is built by parsing
the file with `robot.api.parsing` and written back to the file. `canvas.json` becomes, at most,
a cache for layout data that Robot Framework cannot hold.

## Alternatives considered

- Keep `canvas.json` as the source: blocks every Git and CI workflow in the MVP.
- Store both and reconcile: two sources of truth, conflicts on every external edit.

## Consequences

- The import path (`workspace/import_robot.py`) and the writer must round-trip without loss;
  round-trip tests become a release gate.
- Constructs the canvas cannot model are kept as `raw` steps, never dropped.
- Migration of the storage layer is tracked in Phase 2 of the roadmap.
