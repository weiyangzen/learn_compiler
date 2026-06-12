# Research: sources/rust/tests/ui/statics/static-methods-in-traits2.rs

## Purpose

`sources/rust/tests/ui/statics/static-methods-in-traits2.rs` is a Rust UI-test source file for static item semantics. It acts as a run-pass execution test, directives: run-pass, key declarations include trait Number, fn from and keeps the compiler behavior around `static-methods-in-traits2.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Trait declarations: `Number`, `NumConv`
- Fn declarations: `from`, `to_float`, `main`
- Impl declarations: `Number for f64`, `NumConv for f64`

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- The main risk is reducing the fixture so far that it no longer exercises the specific compiler path implied by its filename and assertions.

## Test and Build Signals

- Compiletest directives: run-pass
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
