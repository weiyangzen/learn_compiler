# Research: sources/rust-bindgen/bindgen-tests/Cargo.toml

## Purpose
Defines the unpublished `bindgen-tests` crate that hosts bindgen test harnesses and dev-only dependencies.

## Important APIs/Data Structures
Dev dependencies include `bindgen` with CLI/experimental features, `owo-colors`, `prettyplease`, `proc-macro2`, `regex`, `shlex`, `similar`, `syn`, and `tempfile`. Features forward logging, static/runtime, and testing-only libclang selectors.

## Control Flow
Cargo uses this manifest for test-only builds; its `build.rs` generates a test module list from headers when present.

## Dependencies
Depends on the workspace bindgen crate and code-formatting/parsing/diffing crates used by tests.

## Integration Points
Part of the top-level workspace and CI test matrix; it supplies broader bindgen regression tests beyond the integration crate.

## Risks
Dev dependency drift can change test output formatting or diffs; feature forwarding must match bindgen; packaging without headers is intentionally tolerated by `build.rs`.

## Test/Build Signals
`cargo test -p bindgen-tests` and CI quickchecking/expectation jobs validate this manifest.
