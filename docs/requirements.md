# Requirements

Users: no-code test engineers who author and run suites visually, and developers running
hardware-in-the-loop (HIL) labs. Deployment: local single-user first; a shared server is an
opt-in mode later.

Each requirement has an ID, a priority (P0 must, P1 should, P2 could) and a status:
**Done** (verified), **Gap** (verified missing or broken), **New** (not built, not verified
either way). "To confirm" marks a statement that still needs checking against the code.

## AST: Source of truth (see [vision.md](vision.md))

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| AST-1 | Saving from the canvas shall write readable `.robot` source that diffs cleanly in Git. | P0 | Done (deterministic writer) |
| AST-2 | The `.robot` file shall be the source of truth, read and written through `robot.api.parsing`; the canvas JSON becomes derived or is removed. | P0 | Gap: `.canvas.json` is the source today |
| AST-3 | Editing a `.robot` file outside Robotstudio shall update the canvas on reload. | P0 | Gap |
| AST-4 | Formatting and comments the canvas does not model shall survive a canvas edit. | P1 | To confirm |

## DBG: Debugging

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| DBG-1 | A failed run shall highlight the failing block on the canvas. | P1 | New |
| DBG-2 | Users shall set breakpoints on blocks and step over keywords. | P2 | New |
| DBG-3 | Variable values shall be inspectable while paused. | P2 | New |

## REC: Recorder and inspector

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| REC-1 | Clicking an element in a browser shall create a call block with its selector and keyword. | P2 | New |
| REC-2 | Desktop UI capture shall do the same for non-browser applications. | P2 | New |

## AI: MCP context

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| AI-1 | MCP shall expose the environment's keywords through libdoc. | P0 | Done |
| AI-2 | MCP shall expose the last failing run's `output.xml` details per test and keyword. | P1 | To confirm (`studio_get_run` returns a summary) |
| AI-3 | MCP shall expose the current page structure (DOM or accessibility tree) for selector generation and self-healing. | P2 | New |
| AI-4 | AI shall generate `.robot` from a plain-language test case (for example a Jira case) using only the project's keywords and its rules file. | P1 | New |
| AI-5 | An agent shall drive a real browser through Playwright MCP, inspect the DOM, and save the resulting test. | P2 | New |
| AI-6 | A rules file for AI generation (`copilot-instructions.md`-style) shall be editable in the UI and stored in the repository. | P1 | New |

## ENV: Environments

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| ENV-1 | Robotstudio shall install a suite's libraries and browser drivers into an isolated environment (uv, or rcc/Conda) before Play. | P1 | New |

## EDT: Editor

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| EDT-1 | Selecting a suite shall load its blocks without errors. | P0 | Done |
| EDT-2 | Editing blocks and saving shall regenerate Robot source identical to the original apart from the edit. | P0 | Done (demo suite only) |
| EDT-3 | Importing an existing `.robot` file, editing it and regenerating shall lose no content; anything the editor cannot represent is kept as a RAW block. | P0 | To confirm |
| EDT-4 | "New Suite" shall create a blank suite with a unique name and never overwrite an existing suite. | P0 | Gap: it writes the demo over `robotstudio-demo` |
| EDT-5 | A suite whose `.robot` file is missing shall load by regenerating it, not return 404. | P1 | Gap |
| EDT-6 | Suite settings (documentation, suite and test setup/teardown, resources, variables, tags, timeout, metadata) shall be editable in the UI. | P1 | Gap: preserved on save, not editable |
| EDT-7 | Documentation and RAW blocks shall support multi-line text. | P2 | Gap: Blockly core has no multi-line field; line breaks show as ⏎ |
| EDT-8 | Call blocks shall show the keyword's argument names from libdoc. | P2 | New |
| EDT-9 | The dev server shall proxy `/api` correctly both inside and outside Docker Compose. | P1 | Gap: proxy targets `backend` |

## LIB: Libraries and resources

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| LIB-1 | Users shall add and remove libraries for the keyword catalog from the UI, beyond the 7 defaults. | P1 | Gap: only `ROBOTSTUDIO_LIBRARIES` at start-up |
| LIB-2 | Libraries that fail to load shall be shown in the UI with their error. | P1 | To confirm (API returns failures) |
| LIB-3 | Resource files shall be importable, and their keywords shall appear in the toolbox. | P1 | New |
| LIB-4 | Suite variables shall be editable in the UI. | P1 | Gap (see EDT-6) |
| LIB-5 | Custom Python libraries (for example HIL device drivers) in the workspace shall be discoverable. | P1 | New |
| LIB-6 | The default catalog shall include Browser (Playwright), RequestsLibrary and DatabaseLibrary. | P1 | To confirm |

## RES: Results and history

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| RES-1 | The UI shall list past runs with status, duration and suite, filterable by status and suite. | P1 | Gap: API has `/api/runs`, UI shows only the latest run |
| RES-2 | The UI shall open a run's `log.html` and `report.html`. | P1 | Gap |
| RES-3 | The UI shall show a run's console output. | P2 | Gap |
| RES-4 | Two runs of the same suite shall be comparable per test. | P2 | New |
| RES-5 | Every run shall be exportable as JUnit, CSV, JSON and bundle ZIP. | P0 | Done |

## SEC: Security

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| SEC-1 | By default the server shall listen on 127.0.0.1 only, including the Docker setup. | P0 | Gap: Docker binds 0.0.0.0 and publishes 8000 |
| SEC-2 | Path parameters (`stem`, `run_id`) shall be validated so no request reads outside the workspace. | P0 | Gap: `run_id` is not validated |
| SEC-3 | Suite execution shall be switchable off (`--no-run`, `ROBOTSTUDIO_ALLOW_RUN`). | P0 | Done |
| SEC-4 | Shared mode shall require authentication for every API route. | P1 | Gap: no auth |
| SEC-5 | Shared mode shall restrict which libraries a run may use (allowlist). | P1 | New |
| SEC-6 | Shared mode shall give each user a separate workspace. | P2 | New |

## UI: IDE shell (see [vision.md](vision.md#ide-layout))

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| UI-1 | The editor shall offer Visual, Code and Flow tabs over the same document, kept in sync. | P0 | Gap: Visual plus read-only preview only |
| UI-2 | Edits in the Code tab shall update the Visual tab. | P1 | New (depends on AST-2, AST-3) |
| UI-3 | The Flow tab shall show a read-only Start-to-End graph of the selected test or task. | P2 | New |
| UI-4 | A Properties panel shall show the selected step's arguments with libdoc docs, required flags and return-value assignment. | P1 | New (pairs with EDT-8) |
| UI-5 | A left explorer shall list tests/tasks and user keywords, plus Keywords, Variables and Locators tabs with search and categories. | P1 | Gap: Blockly toolbox only |
| UI-6 | Blockly blocks shall be restyled as card rows: numbered steps, argument chips, assignment and FOR shown inline. | P1 | New |
| UI-7 | The UI shall use a Robot Framework palette (black, white, RF teal/green) in light and dark themes, not Robocorp purple/navy. | P1 | New (exact values to confirm) |
| UI-8 | A locator store (`locators.json`-style) shall keep named locators with a screenshot preview. | P2 | New (feeds REC-1) |

## TM: Test management (see [vision.md](vision.md#qa-landscape-and-where-robotstudio-fits))

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| TM-1 | Users shall define suite collections: named, ordered groups of suites run together. | P1 | New |
| TM-2 | Users shall define environment profiles (for example QA, Staging, Prod) as variable sets chosen at run time. | P1 | New (pairs with LIB-4) |
| TM-3 | Each run shall record a release/version label, and run history shall filter by it. | P1 | New (extends RES-1) |
| TM-4 | Run results (`output.xml`) shall be pushed to Jira test management, Xray first, then Zephyr Scale; ReportPortal and Allure TestOps as later plugins. | P0 | New (MVP) |
| TM-5 | Tests shall map to Jira case IDs through Robot `[Tags]` (for example `PROJ-1042`), so `.robot` stays the source. | P0 | New (MVP) |
| TM-6 | Test management connectors shall be plugins behind one interface, so new tools are added without changing the core. | P1 | New (Xray is the first plugin) |
| TM-7 | A run shall be linked to a Jira test plan and release, and results shall update that plan. | P0 | New (MVP) |

## CI: Pipeline runs

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| CI-1 | Robotstudio shall generate a GitHub Actions workflow that runs a suite or collection headlessly. | P0 | New (MVP; GitLab CI and Jenkins later as plugins) |
| CI-2 | A "Run Regression" button shall dispatch that workflow without a terminal. | P1 | New (token from settings, never stored in the repository) |
| CI-3 | Pipeline results (`output.xml`, `log.html`, summary) shall return to Robotstudio, linked to the run, release and Jira test plan. | P0 | New (MVP; reuses `RunSummary` and exports) |
| CI-4 | The workflow shall run tests in parallel with `pabot`. | P2 | New |
| CI-5 | The workflow shall take `workflow_dispatch` inputs: version/environment, suite type (Regression, Smoke, E2E, API) and Jira test plan ID. | P0 | New (MVP) |

## GH: GitHub integration

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| GH-1 | Users shall connect a GitHub (or GitHub Enterprise) repository with a token or GitHub App, kept outside the repository. | P0 | New (MVP) |
| GH-2 | Saving shall commit `.robot` changes to a branch and open a pull request from the UI. | P1 | New |
| GH-3 | The UI shall show GitHub Actions run status and link to each run. | P1 | New |

## KW: Custom keywords and integrations

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| KW-1 | Users shall create a Python keyword library from a template in the UI, saved in the workspace. | P1 | New (builds on LIB-5) |
| KW-2 | A serial/COM port template (pyserial) shall expose device commands as keywords. | P1 | New |
| KW-3 | An external-executable template (Process library or `subprocess` with a timeout) shall expose a proprietary `.exe` as keywords. | P1 | New |
| KW-4 | The keyword catalog shall reload after a workspace library changes, without restarting the server. | P1 | New |
| KW-5 | Users shall turn selected blocks into a user keyword. | P2 | New |

## ENG: Engines

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| ENG-1 | Execution shall sit behind a runner interface so engines other than Robot Framework can be added later. | P2 | To confirm |

## DEP: Distributed execution (see [vision.md](vision.md#deployment-architecture-reference))

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| DEP-1 | A headless worker shall run a suite pulled from a Robotstudio server. | P2 | New |
| DEP-2 | Workers shall connect outbound over HTTPS only, with no inbound ports. | P2 | New |
| DEP-3 | Workers shall be grouped in pools (container, VM, dedicated machine). | P2 | To confirm |
| DEP-4 | An attended mode shall run suites on the user's own desktop on demand. | P2 | To confirm |

## NFR: Non-functional

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| NFR-1 | Supports Python 3.11, 3.12 and 3.13. | P0 | Done (CI matrix) |
| NFR-2 | Runs as one process with a local workspace and no external services. | P0 | Done |
| NFR-3 | The frontend shall not re-implement generation or validation; it calls the API. | P0 | Done |
| NFR-4 | Editor round-trips (EDT-2, EDT-3) shall be covered by automated tests. | P1 | Gap: no frontend tests |
| NFR-5 | README and docs shall match behaviour. | P1 | Gap: README says there is no opt-in run flag |
