# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv/proc-macro-test/Cargo.toml

## Purpose

Defines the lightweight `proc-macro-test` crate that exposes the path to a separately built fixture proc-macro dylib for tests.

## Important APIs and Data Structures

The manifest declares a no-doctest library and a build dependency on `cargo_metadata`. The crate itself contains only the exported dylib location constant in `src/lib.rs`.

## Control Flow

Cargo runs `build.rs`, which builds the `imp` proc-macro crate and sets `PROC_MACRO_TEST_LOCATION`; then this crate compiles a library embedding that path.

## Dependencies

Depends on `cargo_metadata` for parsing JSON build messages from the nested fixture build.

## Integration Points

Used as a dev dependency by `proc-macro-srv` and `proc-macro-srv-cli` tests to locate a real proc-macro dylib with known macro exports.

## Risks

The fixture only works on nightly or with `RUSTC_BOOTSTRAP`; otherwise the build script sets an empty location and tests that require the dylib will fail or panic when used.

## Test and Build Signals

Signals are successful build-script execution, nonempty `PROC_MACRO_TEST_LOCATION`, and downstream tests listing/expanding fixture macros.
