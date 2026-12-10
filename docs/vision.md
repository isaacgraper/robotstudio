# Vision

Robotstudio revives the Automation Studio idea presented at RoboCon: a visual, bidirectional
IDE native to Robot Framework.

## Positioning against generic orchestrators (n8n)

n8n stores flows as proprietary JSON and runs a `.robot` file as an external black box.
Robotstudio treats the `.robot` file as the program and the canvas as a view of it.

| Dimension | Generic orchestrator (n8n) | Robotstudio |
| --- | --- | --- |
| Code vs. graph | Proprietary JSON; `.robot` called from the command line | Bidirectional sync through Robot's AST: blocks write clean `.robot`, editing `.robot` updates the canvas |
| Node catalog | Slack, Gmail, Postgres nodes; no knowledge of the Python environment | libdoc introspection of installed libraries (Browser, Selenium, Requests, custom libs) as typed blocks |
| AI (MCP) | Agents orchestrate generic API calls | MCP sees the robot's real context: local keywords, current DOM or UI, selectors, `output.xml` failures |
| Debug | Pass or fail for the whole command; open `log.html` separately | Step-over, breakpoints on blocks, live `${var}` inspection, failing block highlighted |
| Element capture | None; find XPath, CSS or coordinates elsewhere | Recorder and inspector: clicking the screen or browser creates the block with its selector and keyword |

## MVP differentiators

1. **Zero lock-in.** The `.robot` file is the single source of truth, read and written through
   `robot.api.parsing`. Developers work in VS Code and analysts on the canvas, in the same repository.
2. **MCP with Robot context.** Expose the environment's keywords (libdoc), the open page or
   screen structure (accessibility tree or DOM), and the last failing `output.xml` for
   self-healing selectors on the canvas.
3. **Isolated environments.** Manage dependencies (uv or rcc/Conda) behind the scenes, so no
   manual Python, browser-driver or environment-variable setup is needed before Play.

## Where the code stands today

- The canvas document (`<stem>.canvas.json`) is the source of truth and `.robot` is generated
  from it. Differentiator 1 inverts this. That is an architectural change (AST-2).
- libdoc introspection exists (`keywords/catalog.py`), with 7 default libraries.
- The MCP server exists (16 tools), but has no DOM, UI or failure context.
- There is no debugger, recorder or environment management.

## IDE layout

Reference: Automation Studio's layout, not its colours.

- **Views:** Visual, Code and Flow tabs over one document. Visual and Code sync both ways; Flow
  is a Start-to-End graph.
- **Left panel:** Tasks, User Keywords, and Keywords / Variables / Locators with search and
  categories (Control, Built-in, ...).
- **Center:** numbered step cards with inline argument chips, assignment rows
  (`people = Get List ...`) and FOR rows. Robotstudio keeps Blockly and restyles it this way.
- **Right:** a Properties panel with input arguments, a locator with a screenshot preview, and
  assigned return values.
- **Locators:** a recorder saves to a `locators.json`-style store.
- **Look:** Robot Framework's palette (black, white, RF teal/green), not Robocorp purple/navy.

Market context: vibe coding is the new drag-and-drop (Sema4.ai Runbooks). Alternatives include
n8n, Make and Power Automate; OpenRPA, TagUI and BotCity Studio; Katalon and Testim.

## AI-driven test platform

Robotstudio is an AI-driven test platform. The MVP runs on Robot Framework only; the runner
is meant to accept other engines later (ENG-1).

- **Engine:** Robot Framework with Browser (Playwright) for web and black-box tests, and
  RequestsLibrary or DatabaseLibrary for white-box checks in the same `.robot` file. Later:
  AppiumLibrary (mobile), RPA.Windows or FlaUI (desktop and legacy ERP).
- **Connect anything:** any system Python can reach becomes keywords: a device on a COM port,
  a proprietary `.exe`, an internal API. Users create their own keyword libraries from
  templates and see them as blocks (KW).
- **No IDE for QA:** record with `rfbrowser` or Playwright codegen; AI turns the raw steps into
  project keywords, guided by a rules file in the repository (AI-4, AI-6). Agentic mode: the AI
  drives the browser through Playwright MCP and saves the test (AI-5).
- **MVP loop (Jira + Xray + GitHub):**
  1. QA builds the test plan for a release in Jira (Xray or Zephyr Scale), mixing manual and
     automated cases. Each case has an ID such as `PROJ-1042`, used as a `[Tags]` value.
  2. A GitHub Actions `workflow_dispatch` run takes version/environment, suite type and test
     plan ID, and runs in parallel with `pabot`.
  3. `output.xml` goes to Xray, and the plan updates with status, screenshots and videos.
- **Why it beats closed tools:** no lock-in (tests stay plain Robot Framework in GitHub),
  parallel runs without per-node licences, and traceability from Jira case to commit.

## QA landscape and where Robotstudio fits

- **Katalon Studio:** the closest match to Automation Studio, built for QA. Manual (visual)
  steps chosen from keyword tables, switchable to script (Groovy/Java). Native Test Cases,
  Test Suites, Test Suite Collections, environment profiles (QA, Staging, Prod) and reports.
  Covers Web, API and Mobile.
- **TestSigma, mabl:** for non-technical testers. Steps in plain English (NLP), a recorder for
  screen elements, regression suites per version without a code editor.
- **Keeping Robot Framework without VS Code** today means assembling three tools:
  - Plans, suites and versions in a TMS (Qase, Testmo, Zephyr for Jira).
  - Test creation by vibe coding (Cursor, or VS Code with Cline or Copilot) from the TMS scenario.
  - Execution without a terminal through CI (GitHub Actions, GitLab CI, Jenkins), with
    `log.html` attached to the release.

Robotstudio's angle: one open-source tool for that stack. The canvas and AI write the same
`.robot`, suites gain collections and environment profiles (TM), runs go through CI (CI), and
results flow back to the TMS.

## Deployment architecture reference

Reference: the Robocorp deployment model.

- **Control plane:** Control Room as SaaS, behind Auth0, reaching self-hosted workers over
  HTTPS through the customer firewall.
- **Unattended workers:** on-demand agent containers from a runtime provisioner on Kubernetes;
  Windows VMs (optionally managed by fleet managers such as SCCM); dedicated Windows machines.
- **Attended bots:** an Assistant app on users' Windows desktops.
- **Resources:** workers reach on-prem applications (SAP, EBS, databases).

Robotstudio path: a local single process today (NFR-2), then an opt-in shared server
(SEC-4 to SEC-6), then outbound-only workers (DEP-1 to DEP-4).
