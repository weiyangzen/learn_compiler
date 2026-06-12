# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv-cli/src/version.rs

## Purpose

Defines the version display data printed by the CLI and used in client diagnostics when server compatibility fails.

## Important APIs and Data Structures

Key structures are `CommitInfo` and `VersionInfo`, plus `VersionInfo`'s `Display` implementation and the `version()` const function. Version data is sourced from `CFG_RELEASE`, `CFG_RELEASE_CHANNEL`, `RA_COMMIT_SHORT_HASH`, `RA_COMMIT_HASH`, and `RA_COMMIT_DATE` compile-time environment variables.

## Control Flow

At runtime, callers call `version()` to construct a `VersionInfo`. Display prints the release version and, when present, the short hash and commit date in parentheses.

## Dependencies

Depends on build-script-provided environment variables and `std::fmt`. It has no external runtime dependencies.

## Integration Points

`src/main.rs` uses this module for `--version` output. `proc-macro-api::process::spawn` may execute the binary with `--version` to include a human-readable server version in too-new-server errors.

## Risks

Fallback version is `0.0.0` when `CFG_RELEASE` is absent. `release_channel` and full commit hash are stored but not printed by `Display`, so consumers wanting that detail must access fields directly within the crate.

## Test and Build Signals

Build signals are the CLI `--version` output and build-script env propagation. There are no direct unit tests in this file.
