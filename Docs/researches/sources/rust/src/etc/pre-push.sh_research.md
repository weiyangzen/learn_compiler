# Research: sources/rust/src/etc/pre-push.sh

## Purpose
This shell hook runs Rust's tidy checks before `git push`. It is intended to be copied into `.git/hooks/pre-push` and prevents pushes from a dirty tree or from code that fails tidy.

## Important APIs/data structures
The script consumes the standard pre-push stdin records: `LOCAL_REF LOCAL_SHA REMOTE_REF REMOTE_SHA`. It uses `git status --porcelain --untracked-files=no`, `git rev-parse --show-toplevel`, and the repository `./x test tidy` command. The `TIDY_PRINT_DIFF=1` environment variable requests useful diffs from tidy subchecks.

## Control flow
The script first scans all pre-push ref updates. If every update is a branch deletion, it skips tidy and exits successfully. Otherwise it rejects the push if tracked files are dirty, changes to the repository root, and runs `./x test tidy --set build.locked-deps=true --extra-checks auto:py,auto:cpp,auto:js`. On tidy failure it prints a `--no-verify` escape-hatch message and exits nonzero.

## Dependencies
It depends on Bash, Git, the repository root containing `x`, and the Rust bootstrap/tidy machinery. It also assumes the pre-push hook input format provided by Git.

## Integration points
The file integrates with local developer Git hooks, not with the normal build automatically. Tidy itself integrates with Python, C++, JavaScript, dependency locking, and bootstrap policy checks.

## Risks
The dirty-tree check ignores untracked files, which is intentional but can miss generated files that affect local testing. The script uses `set -Euo pipefail`, so unset variables or command failures stop execution; this is good for hooks but can surprise users with unusual shell environments. Long tidy runs can slow pushes, leading users to bypass the hook.

## Test/build signals
A useful smoke test is feeding deletion-only and normal pre-push records to the script in a clean checkout. The primary build signal is the exit code from `./x test tidy` with locked dependencies and extra auto checks enabled.
