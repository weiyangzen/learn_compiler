# Research: sources/pahole/.github/workflows/lint.yml

## Purpose
This GitHub Actions workflow runs ShellCheck against repository shell scripts on pull requests and pushes to `master` or `next`.

## Important APIs/data structures
The workflow name is `lint`. It defines a single `shellcheck` job on `ubuntu-latest`. It uses `ludeeus/action-shellcheck@master` and sets `SHELLCHECK_OPTS=--severity=error`.

## Control flow
The job checks out the repository, then invokes the ShellCheck action. The action discovers shell scripts and fails on findings at error severity or higher.

## Dependencies
It depends on GitHub Actions, `actions/checkout@v4`, and the third-party ShellCheck action. The action's `master` ref is fetched dynamically.

## Integration points
This workflow validates scripts such as files under `.github/scripts`. It complements build/test workflows by catching shell issues before runtime.

## Risks
Using an action pinned to `master` can change lint behavior without repository changes. Only ShellCheck's discovered files are analyzed; non-standard script names may be missed depending on action defaults. Severity filtering may allow warnings that are still worth addressing.

## Test/build signals
Passing this workflow indicates ShellCheck found no error-level issues in discovered shell scripts.
