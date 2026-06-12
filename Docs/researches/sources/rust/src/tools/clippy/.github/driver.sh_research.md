# Research: sources/rust/src/tools/clippy/.github/driver.sh

## Purpose

`driver.sh` validates `clippy-driver` behavior in CI. It checks sysroot discovery, `--sysroot` handling, argument-file handling, cargo-clippy integration, lint output, and `--rustc` compatibility with rustc.

## Important APIs and Data Structures

The script uses `OS` to set platform-specific dynamic library paths. It calls `rustc --print sysroot`, `target/debug/clippy-driver`, `target/debug/cargo-clippy`, creates temporary arg files and Rust files, normalizes stderr, and compares outputs with `diff`.

## Control Flow

The script configures runtime library paths, verifies several sysroot override paths, runs cargo-clippy with conflicting `SYSROOT`/`RUSTFLAGS`, checks a direct lint invocation against expected UI stderr, then compares `clippy-driver --rustc` output to rustc for version and compilation behavior.

## Dependencies

It depends on Bash, a built debug Clippy binary set, rustc, diff, sed, and platform path utilities such as `cygpath` on Windows. It expects `tests/ui/char_lit_as_u8.rs` and its stderr baseline.

## Integration Points

This script is invoked by Clippy PR and merge-queue workflows after building tests. It exercises the user-facing driver wrappers that connect Clippy to rustc and Cargo.

## Risks

Platform-specific library path setup can break with toolchain layout changes. Stderr normalization is narrow, so diagnostic wording changes can require baseline updates. Process substitution and shell behavior must be supported by the runner shell.

## Test and Build Signals

Signals include all `test` comparisons passing, expected lint stderr matching the UI baseline, cargo-clippy accepting a single sysroot argument, and `--rustc` mode matching rustc output.
