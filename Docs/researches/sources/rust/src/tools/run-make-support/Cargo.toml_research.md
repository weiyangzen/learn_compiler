# Research: sources/rust/src/tools/run-make-support/Cargo.toml

## Purpose
This manifest defines the `run-make-support` library crate used by Rust run-make tests.

## Important APIs/Data Structures
The manifest configures crate metadata and its dependency set for command wrappers, object inspection, diffing, regexes, JSON, temp files, wasm parsing, and rustdoc JSON typing. The exact public API is assembled in `src/lib.rs`.

## Control Flow
Cargo builds the support library and its unit tests. Test recipes link this crate through bootstrap/compiletest rather than invoking it as a standalone tool.

## Dependencies
Dependencies include local build helpers and external crates re-exported to tests such as `object`, `regex`, `similar`, `tempfile`, `wasmparser`, `serde_json`, and others declared by the manifest.

## Integration Points
This crate is consumed by run-make tests to avoid duplicated shell scripts and ad hoc command handling. Its dependency choices determine what helper crates are available to tests through `lib.rs` re-exports.

## Risks
Adding dependencies here expands bootstrap's test-support build graph. Because this crate is shared by many tests, dependency or feature changes can affect broad CI coverage.

## Test/Build Signals
Successful build means helper APIs are available to run-make tests. Unit tests under modules such as `assertion_helpers` and `diff` validate selected behavior.
