# Research: sources/rust/src/tools/miri/.github/workflows/setup/action.yml

## Purpose
This composite GitHub Action centralizes Miri CI setup: showing toolchain versions, caching Cargo state, installing helper tools, and installing the Miri-specific master toolchain.

## Important APIs/data structures
It defines one optional input, `toolchain_flags`, passed to `./miri toolchain`. Steps use `actions/cache@v5` and shell commands under Bash.

## Control flow
The action prints stable Rust versions, restores/caches Cargo registry/git/bin state keyed by OS, architecture, Cargo.lock hash, and version suffix, installs `rustup-toolchain-install-master` plus `hyperfine` on cache misses, optionally updates `rust-version` to latest rustc HEAD for scheduled events, runs `./miri toolchain`, and prints the resulting Miri toolchain versions.

## Dependencies
It depends on `rustup`, `cargo`, `actions/cache`, network access for cargo installs and `git ls-remote`, and the repository's `./miri` script.

## Integration points
`ci.yml` uses this action in test, style, and coverage jobs, optionally passing host toolchain flags for cross-target matrices.

## Risks
Caching installed binaries can mask tool update needs until the cache key changes. Scheduled runs mutate `rust-version` before toolchain installation, which is intentional but affects downstream job behavior.

## Test/build signals
Successful action execution is indicated by printed stable and Miri toolchain versions and a completed `./miri toolchain` step.
