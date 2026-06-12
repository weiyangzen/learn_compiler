# Research: sources/rust/tests/ui/structs/struct-partial-move-2.rs

## Purpose

`sources/rust/tests/ui/structs/struct-partial-move-2.rs` is a Rust UI-test source file for struct language behavior. It acts as a run-pass execution test, directives: run-pass, key declarations include struct Partial, fn f and keeps the compiler behavior around `struct-partial-move-2.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Partial`, `S`
- Type declarations: `Two`
- Fn declarations: `f`, `main`
- Impl declarations: `S`, `Drop for S`
- Exercised APIs and mechanisms: runtime equality assertions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- The main risk is reducing the fixture so far that it no longer exercises the specific compiler path implied by its filename and assertions.

## Test and Build Signals

- Compiletest directives: run-pass
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
