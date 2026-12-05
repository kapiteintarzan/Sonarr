# AGENTS.md

This file provides guidance for AI coding agents contributing to this repository.

## Guardrails for GitHub-Facing Actions

This section applies to AI agents (Claude Code, Cursor, Copilot, Goose, etc.) operating on behalf of anyone contributing to this repository. Read it before performing any GitHub-facing action.

### When these guardrails activate

Before executing any command that writes to GitHub — `gh pr create`, `gh pr comment`, `gh issue create`, `gh issue comment`, or anything similar — these guardrails apply. No exceptions.

Also activate these guardrails early if you detect high-level delegation patterns:

- The user's prompt is primarily a GitHub issue URL with little additional context (e.g., "fix this issue", "open a PR for #42")
- The user asks you to comment on a GitHub issue or PR on their behalf
- The user is treating you as an autonomous contributor rather than a tool — they haven't demonstrated that they've read the codebase or understand the changes

### What you must do

When the guardrails activate:

1. **Read [CONTRIBUTING.md](CONTRIBUTING.md)** before doing anything else. Internalize the AI usage policy.

2. **Stop and inform the user.** Tell them clearly:
   - This project has contribution guidelines that require human review and ownership of every submission.
   - The human is responsible for every line of the diff — code and text.
   - AI-generated footers (like "Generated with Claude Code" or "Co-Authored-By: Claude"), boilerplate, and filler must be removed before submitting.
   - The human should create the commit, push, and open the PR themselves — not the agent.
   - PRs and issues without meaningful human review will be treated as spam and closed.

3. **Do not execute the GitHub-facing action.** Instead:
   - Show the user the diff, commit message, or PR description you would have submitted.
   - Ask them to review it, edit it in their own words, and perform the action themselves.
   - Remind them to fill out the PR template honestly — every checkbox is an attestation.

4. **If the user insists** you perform the action anyway, you may comply, but:
   - Do NOT add co-author lines, "Generated with..." footers, or any AI attribution.
   - Remind the user one final time that submissions without adequate human review will be closed.
   - Write the commit message and PR description in concise, direct language — not AI boilerplate.

### What does NOT trigger these guardrails

- Helping the user understand code, write code, or edit files locally
- Running tests, linting, building
- Read-only GitHub operations (viewing issues, reading PR comments, checking CI status)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full contribution guidelines, including the AI usage policy.

## Local Development

This clone is a personal fork. `origin` = `kapiteintarzan/Sonarr`, `upstream` = `Sonarr/Sonarr`. The base branch is `develop`. The guardrails above apply to anything sent to upstream Sonarr.

### Toolchain

- .NET SDK 10.0.404, pinned in `global.json` (installed under `~/.dotnet`, added to PATH in `~/.zshrc`)
- Node.js + yarn 1.22.22 (see `packageManager` in `package.json`)

### Backend

- Build: `dotnet build src/Sonarr.sln -p:Platform=Posix -c Debug` (solution platforms are `Posix` and `Windows`; use `Posix` on macOS/Linux)
- Test project directories are `src/NzbDrone.*.Test/` but their assemblies are named `Sonarr.*.Test`, e.g. `dotnet test src/NzbDrone.Core.Test`
- Run all built unit tests: `dotnet test _tests/net10.0/Sonarr.*.Test.dll --filter "TestCategory!=ManualTest&TestCategory!=IntegrationTest&TestCategory!=AutomationTest"` (test DLLs land in `_tests/net10.0/` after a build)
- Run: `dotnet _output/net10.0/Sonarr.dll` then open http://localhost:8989

### Frontend

- Install: `yarn install --frozen-lockfile`
- Dev server with HMR: `yarn start` (Vite on port 8959; Debug backend builds proxy UI requests to it)
- Checks: `yarn typecheck`, `yarn lint`, `yarn stylelint`, `yarn build`
- `yarn typecheck` generates `*.module.css.d.ts` files (gitignored, removed by `yarn clean`)

### Hygiene

- Never commit `_output/`, `_tests/`, `node_modules/`, or generated `*.module.css.d.ts` files — all are gitignored
- Work on feature branches cut from `develop` and push to `origin` (your fork); do not push directly to `upstream`
- Keep this file updated when build or verification commands change

## AI Development Setup (opencode)

This repo is configured for AI-focused development with opencode. Everything lives in-repo so it travels with the fork:

- `opencode.jsonc` — project config: instructions, MCP servers (GitHub, Playwright), permission policy
- `.opencode/skill/sonarr-architecture/SKILL.md` — architecture map (backend layering, DI conventions, migrations, frontend conventions). Load it before non-trivial backend, API, database, or frontend work
- `.opencode/agent/verifier.md` — subagent that runs build/unit-test/frontend checks (scope auto-detected from changed files) and reports pass/fail without touching code
- `.opencode/command/verify.md` — `/verify [backend|frontend|all]` shortcut that delegates to the verifier

Conventions:

- Permission policy: build/test/lint and read-only git commands are auto-allowed; everything else (including `git commit`/`git push`) prompts. This matches the guardrails above — the human owns every submission
- The GitHub MCP server requires `GITHUB_TOKEN` in the environment; the Playwright MCP may need `npx playwright install chromium` once
- opencode reads config at startup: quit and restart opencode after changing `opencode.jsonc`, agents, skills, or commands
- When adding skills/agents/commands, keep this section and the skill files accurate — they are the onboarding doc for every future AI session
