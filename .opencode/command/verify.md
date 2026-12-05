---
description: Verify the current repository state (build, unit tests, frontend checks) via the verifier subagent
---

Delegate to the `verifier` subagent (task tool) to verify the current repository state.

Scope hint from the user: "$ARGUMENTS" - if empty, let the verifier auto-detect scope from changed files.

When the verifier reports back:

1. Summarize which checks ran and their PASS/FAIL/SKIP status.
2. For every failure, quote the failing test name or the `file:line` plus error verbatim (trimmed).
3. Do not fix anything unless the user explicitly asks - instead propose the smallest next step (e.g. which file/test to look at).