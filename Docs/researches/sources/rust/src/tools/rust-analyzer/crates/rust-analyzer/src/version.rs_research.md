# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/version.rs

## Purpose
This file represents the rust-analyzer build version and optional git metadata. It provides the data shown by version commands and diagnostic output.

## Important APIs and Data Structures
`CommitInfo` stores short hash, full hash, and commit date. `VersionInfo` stores the release version string, optional release channel, and optional commit info. `version()` is a `const fn` that reads compile-time environment variables.

## Control Flow
`version()` reads `CFG_RELEASE`, falling back to `0.0.0`, reads `CFG_RELEASE_CHANNEL`, and constructs `CommitInfo` only if all three `RA_COMMIT_*` variables exist. `Display` prints the version and appends short commit hash/date when present.

## Dependencies
The file only depends on `std::fmt` and Rust compile-time `option_env!`.

## Integration Points
CLI version output and server metadata can call `version()` without runtime IO. Bootstrap or build scripts provide the environment values.

## Risks
Partial commit metadata is silently dropped. The doc comment says "cargo's version" in one place, likely inherited wording. Missing build variables produce `0.0.0`, which is appropriate for dev but can obscure packaging mistakes.

## Test/Build Signals
Build-time signal is correct propagation of `CFG_RELEASE`, `CFG_RELEASE_CHANNEL`, and `RA_COMMIT_*`. Unit tests could exercise `Display`, but the core behavior is compile-time environment dependent.
