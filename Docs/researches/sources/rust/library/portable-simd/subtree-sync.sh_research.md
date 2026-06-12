# Research: sources/rust/library/portable-simd/subtree-sync.sh

## Purpose
Automates synchronization between the Rust repository's `library/portable-simd` subtree and an external portable-simd repository.

## Important APIs/Data Structures
Bash script with `set -eou pipefail`, `git fetch` operations, root and `origin/master` checks, lazy download of a custom `git-subtree.sh`, date-based branch names, and `push`/`pull` cases that call subtree push or pull with prefix `library/portable-simd`.

## Control Flow
The script fetches both repositories, verifies it is run from the Rust git root and that the current checkout matches `origin/master`, ensures the subtree helper exists, computes today's date, then either pushes Rust subtree content into an upstream branch and merges it externally or creates a Rust branch and pulls from the external repository.

## Dependencies
Depends on bash, git, network access for fetch/curl, the custom subtree helper URL, an external repository path passed as `$2`, and the action argument `$1` being `push` or `pull`.

## Integration Points
Supports maintainers moving changes between rust-lang/rust and the portable-simd upstream project while preserving subtree history.

## Risks
The script assumes exact branch names, a clean conceptual starting point at `origin/master`, and a reachable custom subtree script. It does not show an explicit default case for unknown actions, so invalid usage may silently do only setup work. Merge conflicts are expected and handed to the maintainer.

## Test/Build Signals
Operational signals are successful branch creation messages or early exit errors for wrong working directory, stale checkout, fetch failures, or subtree merge conflicts.
