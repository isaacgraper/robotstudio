# Feature specs

Every feature gets a spec before code. A spec says what changes and how we will know it works;
it is the contract a PR is reviewed against.

## Rules

- One spec per feature, named `NNNN-short-title.md`, copied from [0000-template.md](0000-template.md).
- It names the requirement IDs it implements (from [../requirements.md](../requirements.md)).
- It has a **Backend** section only if the backend changes (a model, route, storage, MCP tool or
  CLI command), and a **Frontend** section only if the frontend changes (a page, component, or
  `types/canvas.ts`). Delete the section that does not apply.
- Decisions that bind future work go into an ADR in [../adr/](../adr/), and the spec links it.
- Status moves `Draft` → `Approved` → `In progress` → `Done`. A spec is `Approved` when its PR
  merges; the implementation follows in its own branch.

## Index

| Spec | Title | Requirements | Status |
|------|-------|--------------|--------|
| [0001](0001-connect-github-repo.md) | Connect a GitHub repository | GH-1 | Draft |
