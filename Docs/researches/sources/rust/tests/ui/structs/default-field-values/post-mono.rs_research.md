# Research: sources/rust/tests/ui/structs/default-field-values/post-mono.rs

## Purpose

`sources/rust/tests/ui/structs/default-field-values/post-mono.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, directives: build-fail, revisions: direct indirect, ignore-parallel-frontend post-monomorphization errors, key declarations include struct Z, fn indirect and keeps the compiler behavior around `post-mono.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Z`
- Fn declarations: `indirect`, `main`
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

## Dependencies

- Crate attributes: `#![feature(default_field_values)]`

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Compiletest directives: build-fail, revisions: direct indirect, ignore-parallel-frontend post-monomorphization errors
- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `^ ERROR attempt to divide '1_usize' by zero`.
