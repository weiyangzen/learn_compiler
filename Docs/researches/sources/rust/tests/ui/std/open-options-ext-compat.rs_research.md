# Research: sources/rust/tests/ui/std/open-options-ext-compat.rs

## Purpose

`sources/rust/tests/ui/std/open-options-ext-compat.rs` is a Rust UI-test source file for standard library behavior. It acts as a check-pass compilation test, directives: only-windows, check-pass, source note: Regression test for https://github.com/rust-lang/rust/issues/153486 Ensures that `OpenOptionsExt` remains implementable by downstream crates, key declarations include struct MockOptions, fn access_mode and keeps the compiler behavior around `open-options-ext-compat.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `MockOptions`
- Fn declarations: `access_mode`, `share_mode`, `custom_flags`, `attributes`, `security_qos_flags`, `main`
- Impl declarations: `OpenOptionsExt for MockOptions`
- Imported or linked items: `use std::os::windows::fs::OpenOptionsExt`
- Exercised APIs and mechanisms: open-options API.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Source-level dependencies: `use std::os::windows::fs::OpenOptionsExt`

## Integration Points

- Located under `tests/ui/std`, so it is consumed by rustc compiletest as part of the UI suite for standard library behavior.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- The main risk is reducing the fixture so far that it no longer exercises the specific compiler path implied by its filename and assertions.

## Test and Build Signals

- Compiletest directives: only-windows, check-pass
- Expected mode: check-pass compilation test.
