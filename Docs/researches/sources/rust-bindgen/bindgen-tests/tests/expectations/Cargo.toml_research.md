# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/Cargo.toml

## Purpose
Defines the `tests_expectations` crate that compiles generated bindgen expectation files as Rust tests and layout checks.

## Important APIs/Data Structures
Dependencies include `block`, `libloading`, and `objc`. The manifest overrides lint policy to allow generated-code naming, dead code, unexpected cfgs, safety-doc gaps, argument counts, transmute patterns, and other generated constructs.

## Control Flow
Cargo builds this unpublished crate with workspace Rust version/edition, runs its build script, and compiles expectation files under `tests` plus generated libclang-version-specific modules.

## Dependencies
Depends on workspace dependency inheritance and generated Rust files that intentionally do not follow normal style.

## Integration Points
This crate is run directly by CI's `test-expectations` job across Ubuntu, ARM Ubuntu, and macOS.

## Risks
Lint overrides must be kept in sync with Rust compiler/clippy changes; generated expectation files can contain platform-specific cfgs and ABI assumptions; Cargo workspace lint inheritance cannot be overridden from the root, so this manifest duplicates needed sections.

## Test/Build Signals
`cd bindgen-tests/tests/expectations && cargo test` is the main validation signal.
