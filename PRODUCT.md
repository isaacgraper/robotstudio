# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Primary: QA and test engineers without a coding background who build and run Robot Framework
tests on a visual canvas. Secondary: developers and HIL lab engineers who write custom keyword
libraries (devices on COM ports, proprietary executables, internal APIs) and review `.robot`
files in Git.

## Product Purpose
Robotstudio is an open-source, AI-driven test platform for Robot Framework. It revives the
Automation Studio idea presented at RoboCon. People author tests visually or with AI, keep plain
`.robot` files, and run them locally or through CI. Success: a QA engineer goes from a Jira test
case to a passing automated run, with results reported back to the Jira test plan, without
opening an IDE or a terminal.

## Positioning
The `.robot` file is the source of truth, not a proprietary flow format. The canvas, the code
view and AI all edit the same file. There is no lock-in, and anything Python can reach becomes
keywords and blocks.

## Operating Context
- Local single-user app first (FastAPI plus a React SPA), with an MCP server for AI agents.
- MVP loop: a Jira test plan (Xray), `[Tags]` case IDs, a GitHub Actions `workflow_dispatch`
  run, and results pushed back to Xray.
- Tests live in GitHub repositories. See `docs/vision.md`, `docs/requirements.md` and
  `docs/roadmap.md`.

## Capabilities and Constraints
- The engine is Robot Framework only for the MVP. A runner interface for other engines comes later.
- The editor currently uses Blockly. Whether it stays as card rows is open (see UI-6 in
  `docs/requirements.md`).
- IDE layout direction: Visual, Code and Flow views; a left explorer; a Properties panel.
- The frontend never re-implements generation or validation. It calls the API.

## Brand Commitments
- Robot Framework identity: black, white and RF teal/green. Never Robocorp's purple/navy.
- Open source and local-first. Shared server and workers are opt-in.

## Evidence on Hand
None yet: no users, testimonials or benchmarks. Do not invent them.

## Product Principles
1. The `.robot` file wins. Every view round-trips to clean Robot Framework.
2. No IDE or terminal needed for QA. Developers can still use theirs.
3. Connect anything through keywords.
4. Local and safe by default. Sharing is explicit.
