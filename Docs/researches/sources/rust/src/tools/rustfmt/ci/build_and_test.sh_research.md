# Research: sources/rust/src/tools/rustfmt/ci/build_and_test.sh

## Purpose
This CI script builds and tests the main rustfmt crate plus the nested `config_proc_macro` and `check_diff` crates with warnings denied.

## Important APIs/Data Structures
The script exports `RUSTFLAGS="-D warnings"` and `RUSTFMT_CI=1`. It reads `CFG_RELEASE_CHANNEL` to decide whether to build the root crate with `--all-features`.

## Control Flow
With `set -euo pipefail`, the script prints `rustc -Vv` and `cargo -V`, builds the main crate with `--locked`, runs `cargo test`, then changes into `config_proc_macro` and `check_diff` to run locked builds and tests for each.

## Dependencies
It depends on Bash, rustc, cargo, lockfiles for all three crates, and an environment variable for the release channel.

## Integration Points
`RUSTFMT_CI=1` affects the `rustfmt_only_ci_test` procedural macro. The nested crate steps validate the lockfiles and manifests researched in this group.

## Risks
Because `CFG_RELEASE_CHANNEL` is referenced under `set -u`, missing the variable fails the script. Denying warnings can turn compiler or lint changes into CI failures.

## Test/Build Signals
The script itself is the signal: successful completion proves locked builds and tests pass for the main crate, config proc macro crate, and check_diff crate.
