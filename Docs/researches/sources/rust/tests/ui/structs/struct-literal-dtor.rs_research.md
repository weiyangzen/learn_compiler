# Research: sources/rust/tests/ui/structs/struct-literal-dtor.rs

## Purpose

`sources/rust/tests/ui/structs/struct-literal-dtor.rs` is a Rust UI-test source file for struct language behavior. It acts as a run-pass execution test, directives: run-pass, key declarations include struct foo, fn drop and keeps the compiler behavior around `struct-literal-dtor.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `foo`
- Fn declarations: `drop`, `main`
- Impl declarations: `Drop for foo`
- Exercised APIs and mechanisms: stdout output.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Crate attributes: `#![allow(non_camel_case_types)]`

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- The main risk is reducing the fixture so far that it no longer exercises the specific compiler path implied by its filename and assertions.

## Test and Build Signals

- Compiletest directives: run-pass
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
