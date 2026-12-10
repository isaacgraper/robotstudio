# 0001. Connect a GitHub repository

- Status: Draft
- Requirements: GH-1
- ADRs: [0003](../adr/0003-robot-source-of-truth.md), [0004](../adr/0004-secrets-outside-repo.md)

## Goal

A user links one GitHub or GitHub Enterprise repository to the workspace, so later MVP steps
(CI-1 workflow generation, GH-2 pull requests, GH-3 run status) have a verified target.

## User story

As a QA engineer, I want to connect our test repository once from the UI, so that Robotstudio
can push suites and trigger runs without me touching Git.

## Scope

In scope:

- One connection per workspace: host, owner, repository, default branch.
- Authentication with a personal access token (classic or fine-grained).
- Verifying the token and repository access against the GitHub REST API.
- Disconnecting, which removes the settings and the stored token.

Out of scope:

- GitHub App installation flow (follow-up; same storage, different credential).
- Cloning, committing or opening pull requests (GH-2).
- Multiple repositories per workspace.

## Backend

Model (`model/integrations.py`):

- `GitHubConnectionIn`: `host` (default `github.com`), `owner`, `repo`, `token` (write-only,
  optional when the token comes from `ROBOTSTUDIO_GITHUB_TOKEN`).
- `GitHubConnection`: `host`, `owner`, `repo`, `default_branch`, `permissions`
  (`pull`, `push`), `has_workflows`, `token_source` (`env` | `keyring`), `verified_at`. Never the
  token.

Secrets (`integrations/secrets.py`), per ADR-0004:

- `get_secret(name)`, `set_secret(name, value)`, `delete_secret(name)`. Environment variable
  first, then `keyring`. Setting a secret when only the environment variable is available
  returns a clear error.

GitHub client (`integrations/github.py`):

- `verify(host, owner, repo, token) -> GitHubConnection`: `GET /repos/{owner}/{repo}` on
  `https://api.github.com` or `https://{host}/api/v3` for Enterprise, with `httpx` and a
  10-second timeout, then `GET /repos/{owner}/{repo}/contents/.github/workflows` on the
  default branch (404 means `has_workflows: false`). Maps 401 to "invalid token", 404 to "repository not found or no access".

API (`api/app.py`):

| Method | Route | Body | Response |
|--------|-------|------|----------|
| GET | `/api/integrations/github` | | `200 GitHubConnection` or `404` when not connected |
| PUT | `/api/integrations/github` | `GitHubConnectionIn` | `200 GitHubConnection`; `400` invalid token; `404` repo not found; `502` GitHub unreachable |
| DELETE | `/api/integrations/github` | | `204` |
| POST | `/api/integrations/github/verify` | | `200 GitHubConnection`, re-checks the stored connection |

Storage: `<workspace>/.robotstudio/integrations.json` holds the non-secret settings, written
atomically like `workspace/store.py`. The token goes to the keyring under `github:<host>`.

CLI and MCP: `robotstudio github connect|status|disconnect`; MCP gets a read-only
`studio_github_status` tool. Neither prints or returns the token.

## Frontend

- Page: a **Settings → Integrations** view, reached from a gear button in the toolbar. The app
  has no router today; this adds a view switch in `App.tsx` (editor | settings), not a router
  dependency.
- Components: `components/settings/IntegrationsPage.tsx` and `GitHubConnectionCard.tsx`.
- Types and client: `types/integrations.ts` mirrors the backend models; `api/client.ts` gains
  `getGitHubConnection`, `connectGitHub`, `verifyGitHub`, `disconnectGitHub`.
- States:
  - Not connected: form with host, owner/repo (accepts a pasted repository URL), token.
  - Connecting: button disabled, inline progress.
  - Connected: repository, default branch, permissions, token source, last verified, a "No
    workflows yet" note when `has_workflows` is false, with
    **Verify** and **Disconnect**.
  - Error: message from the API next to the field it concerns.
- The token field is a password input, is cleared after submit, and is never read back.

## Acceptance criteria

1. Given a valid token with access, when the user connects `owner/repo`, then the card shows the
   repository and its default branch, and `integrations.json` contains no token.
2. Given an invalid token, when the user connects, then the API returns `400` and the form
   shows "Invalid token" without saving anything.
3. Given `ROBOTSTUDIO_GITHUB_TOKEN` is set, when the user connects without entering a token, then
   the connection succeeds with `token_source: env`.
4. Given a connection, when the user disconnects, then `integrations.json` drops the GitHub
   entry and the keyring entry is deleted.
5. Given a repository without `.github/workflows`, when the user connects, then the connection
   succeeds and the card shows "No workflows yet".
6. No API response, log line, run output or export contains the token.

## Test plan

- Backend: pytest for `secrets.py` (env, keyring, neither), `github.verify` with `httpx`
  mocked (200, 401, 404, timeout, workflows present and missing), and the four routes with `TestClient`, including a check that
  responses and `integrations.json` never contain the token.
- Frontend: `npm run build`; manual run through the four UI states against a test repository.

## Dependencies

- `httpx` moves from the dev group to runtime `dependencies`: GitHub is P0, so every install
  needs it.
- `keyring` becomes an optional extra, `robotstudio[keyring]`. Headless and Docker setups often
  have no keyring backend and use `ROBOTSTUDIO_GITHUB_TOKEN` instead.

## Workflow check

`verify` also lists `.github/workflows` on the default branch. If it is missing or empty, the
connection still succeeds and the response sets `has_workflows: false`; the card shows "No
workflows yet" so the user knows CI-1 will add them.
