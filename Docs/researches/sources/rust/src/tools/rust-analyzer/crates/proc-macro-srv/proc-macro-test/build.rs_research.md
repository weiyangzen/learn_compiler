# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv/proc-macro-test/build.rs

## Purpose

Builds the nested `imp` proc-macro fixture crate in an isolated staging directory and exports the produced dylib path to tests.

## Important APIs and Data Structures

Important logic includes nightly/RUSTC_BOOTSTRAP detection, staging directory creation, copying `Cargo.toml`, `build.rs`, and `src/lib.rs`, running cargo build with JSON messages, locating the proc-macro artifact through `cargo_metadata::Message`, and emitting `PROC_MACRO_TEST_LOCATION`.

## Control Flow

The script reruns when `imp` changes. On non-nightly cargo without bootstrap it emits an empty dylib path and returns. Otherwise it builds `proc-macro-test-impl` with a separate target directory under `OUT_DIR`, optionally forwarding `TARGET`, then parses compiler artifacts to find the proc-macro dylib.

## Dependencies

Depends on std filesystem/process APIs, Cargo, optional `TARGET`, `RUSTC_BOOTSTRAP`, and `cargo_metadata` message parsing.

## Integration Points

This build script is the test fixture bridge between ordinary test crates and a real proc-macro dylib. The resulting path is consumed by `proc-macro-test/src/lib.rs` and then by server and CLI tests.

## Risks

Nested cargo builds can deadlock if they share target dirs, which this script avoids by forcing an `OUT_DIR` target directory. Artifact matching supports both old and new Cargo package ID formats, but changes in cargo JSON output could break discovery.

## Test and Build Signals

Signals include build log messages, successful nested `cargo build -p proc-macro-test-impl --message-format json`, and nonempty `PROC_MACRO_TEST_LOCATION` in downstream tests.
