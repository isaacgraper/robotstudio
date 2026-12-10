# Roadmap

Ordered phases. Each phase lists the requirements it closes (see
[requirements.md](requirements.md)) and whether it needs a plan before work starts
(3 or more files, per `CLAUDE.md`).

## MVP: Jira + Xray + GitHub

The MVP closes the loop from Jira to GitHub Actions and back, on Robot Framework only.

1. GH-1: connect a GitHub repository. Plan.
2. TM-5: Jira case IDs through `[Tags]`. 1 to 2 files.
3. CI-1, CI-5: generated GitHub Actions workflow with `workflow_dispatch` inputs. Plan.
4. TM-6, TM-4: connector interface, Xray as the first plugin. Plan.
5. TM-7, CI-3: results update the Jira test plan and return to Robotstudio. Plan.

Then: GH-2, GH-3, CI-2 (Phase 4b), AI-4 and AI-6 (Phase 3b).

## Phase 0: Housekeeping

- EDT-9: fix the dev proxy target. 1 file, no plan.
- NFR-5: correct the README (run flag, features). 1 file, no plan.

## Phase 1: Security (P0)

HIL labs often share a machine, so this comes before new features.

- SEC-1: default to 127.0.0.1, including Docker and Compose. About 3 files, plan.
- SEC-2: validate `run_id` and `stem` everywhere, with tests. About 2 to 3 files.
- SEC-4, SEC-5, SEC-6: shared mode (auth, library allowlist, per-user workspace). Architectural, plan.

## Phase 2: `.robot` as the source of truth (MVP differentiator 1)

- AST-2, AST-3, AST-4: move storage to `.robot` through `robot.api.parsing`, starting from
  `workspace/import_robot.py`, which already parses. Architectural, plan.
- UI-2: editable Code tab, once AST-2 and AST-3 land. Plan.

## Phase 2b: Editor fidelity

- EDT-4: blank "New Suite" with a unique stem. API plus UI, about 3 files, plan.
- EDT-5: regenerate a missing `.robot` file on load. 1 to 2 files.
- EDT-3, NFR-4: import-edit-regenerate tests over sample `.robot` files, and a frontend test harness. Plan.
- EDT-6, LIB-4: settings and variables editor. Plan.
- EDT-7, EDT-8: multi-line field and argument hints. Needs a dependency decision.

## Phase 2c: IDE shell

- UI-7: Robot Framework theme tokens for the app and the Blockly theme. 1 to 2 files.
- UI-6: Blockly card-row restyle (renderer and theme). Plan.
- UI-5, UI-4: left explorer and Properties panel. Plan.
- UI-1: Visual / Code / Flow tab shell. Plan.

## Phase 3: Libraries and resources

- LIB-1, LIB-2: manage catalog libraries from the UI and show load failures. Plan.
- LIB-3, LIB-5: resource files and workspace Python libraries in the catalog. Plan.

## Phase 3c: Custom keywords

- LIB-6: default catalog with Browser, Requests, Database. 1 file.
- KW-1, KW-2, KW-3: library templates (Python, COM port, `.exe`). Plan.
- KW-4: catalog reload. 1 to 2 files.
- KW-5: blocks to user keyword. Plan.

## Phase 4: Results and history

- RES-1, RES-2, RES-3: run history pane with log, report and console views. Plan.
- RES-4: run comparison.
- DBG-1: highlight the failing block after a run. Plan.
- TM-3: release/version label on runs, filter in history. Plan.

## Phase 3b: AI generation

- AI-6: repository rules file, editable in the UI. 1 to 2 files.
- AI-4: generate `.robot` from a plain-language case with project keywords. Plan.

## Phase 4b: Test management and CI

- TM-1, TM-2: suite collections and environment profiles. Plan.
- CI-1: generated CI workflow (GitHub Actions first). 1 to 2 files.
- CI-2: "Run Regression" dispatch button. Plan.
- CI-4: `pabot` parallel runs. 1 file.
- GH-2, GH-3: commit and PR from the UI, Actions run status. Plan.
- TM-4, TM-5: push results to a TMS, mapped through `[Tags]`. Plan.

## Phase 5: Differentiators beyond the MVP

- AI-2, AI-3: Robot-aware MCP context (failures, DOM) for self-healing.
- AI-5: agentic test creation through Playwright MCP.
- ENV-1: isolated environments with uv or rcc.
- DBG-2, DBG-3: breakpoints and step-over.
- REC-1, REC-2: recorder and inspector.
- UI-3: Flow (DAG) view.
- UI-8: locator store, alongside REC-1.

## Phase 6: Distributed execution

- ENG-1: runner interface for engines beyond Robot Framework. Plan.
- DEP-1, DEP-2: outbound-only headless worker. Requires SEC-4, SEC-5, SEC-6. Plan.
- DEP-3, DEP-4: worker pools and attended mode. Plan.
