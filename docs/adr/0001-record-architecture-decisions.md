# 0001. Record architecture decisions

- Status: Accepted
- Date: 2026-12-10

## Context

Robotstudio is being revived as an open-source platform, and decisions so far live in chat
history, PR descriptions and `CLAUDE.md`. New contributors and AI agents cannot see why the
code is shaped the way it is.

## Decision

We will record architecturally significant decisions as ADRs in `docs/adr/`, using the format in
[0000-template.md](0000-template.md) and the process in [README.md](README.md). Feature-level
design lives in `docs/specs/`; a spec links the ADRs it depends on.

## Alternatives considered

- Decisions in PR descriptions only: not discoverable once merged.
- One long design document: hard to review and mixes settled and open questions.

## Consequences

- Each binding decision costs a short document in its PR.
- Superseded decisions stay readable, so history is never lost.
