# Research: sources/rust/tests/ui/structs/default-field-values/field-references-param.rs

## Purpose

`sources/rust/tests/ui/structs/default-field-values/field-references-param.rs` is a Rust UI-test source file for struct language behavior. It acts as a build-pass compilation test, directives: build-pass, key declarations include const fn, struct W, fn new and keeps the compiler behavior around `field-references-param.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `W`, `Z`
- Const declarations: `fn`
- Fn declarations: `new`, `use_generically`, `main`
- Impl declarations: `W<X>`

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test.

## Dependencies

- Crate attributes: `#![feature(default_field_values)]`

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.

## Risks

- The main risk is reducing the fixture so far that it no longer exercises the specific compiler path implied by its filename and assertions.

## Test and Build Signals

- Compiletest directives: build-pass
- Expected mode: build-pass compilation test.
