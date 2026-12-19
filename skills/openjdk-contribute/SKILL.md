---
name: openjdk-contribute
description: Prepare an OpenJDK contribution with Skara — jcheck pre-flight, webrev generation, branch sync, and PR management.
---

# Prepare an OpenJDK contribution with Skara

Use this workflow to validate OpenJDK commits, generate webrevs, and manage pull requests with the Skara CLI.

> **Guardrail:** Do **not** push branches, open pull requests, add PR comments, or run remote-mutating `git pr` / `git push` commands unless the user explicitly asks.

## 1. Verify Skara is available

Skara installs `git-*` subcommands on `PATH`:

```shell
git skara --version
```

## 2. Local pre-flight checks (safe to run anytime)

Run `jcheck` against your commit(s) before proposing a push or PR:

```shell
git jcheck                  # check HEAD against .jcheck/conf rules
git jcheck -r origin/master..HEAD  # check every commit on the branch
```

`git jcheck` verifies OpenJDK repository rules such as whitespace (no tabs, no trailing spaces, proper line endings), executable bits, merge/commit structure, and `.jcheck/conf` constraints.

Inspect commit metadata and issue references locally:

```shell
git info                    # show JBS/issue metadata for HEAD
```

Generate a local webrev (HTML diff for review, written locally under `webrev/`):

```shell
git webrev                  # compare against upstream branch
git webrev -r origin/master # explicit base revision
```

Before proposing a contribution:

1. Confirm `git jcheck` reports no errors.
2. Confirm relevant tests pass (`tier1` and targeted `jtreg` / `gtest` / `micro` tests — see `openjdk-test`).
3. Keep copyright headers updated where appropriate and leave no untracked build or webrev artifacts in the working tree.
4. When a JBS issue exists, follow OpenJDK's PR title convention: `NNNNNNN: Summary` (matching the JBS issue title verbatim).

## 3. Upstream sync and PR management (only when the user asks)

Only run these commands when the user explicitly requests pushing, syncing forks, or creating/updating a pull request:

```shell
git defpath                 # inspect or configure upstream/fork paths
git sync                    # fast-forward personal fork branches from upstream
git pr create               # open an OpenJDK PR (respects Skara PR conventions)
git pr show <id>            # inspect an existing PR
git pr list                 # list open PRs
```
