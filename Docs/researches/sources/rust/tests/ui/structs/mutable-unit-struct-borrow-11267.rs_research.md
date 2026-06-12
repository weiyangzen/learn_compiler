# Research: sources/rust/tests/ui/structs/mutable-unit-struct-borrow-11267.rs

## Purpose

`sources/rust/tests/ui/structs/mutable-unit-struct-borrow-11267.rs` is a Rust UI-test source file for struct language behavior. It acts as a run-pass execution test, directives: run-pass, source note: ! Regression test for https://github.com/rust-lang/rust/issues/11267 Tests that unary structs can be mutably borrowed., key declarations include struct Empty, trait T, fn next and keeps the compiler behavior around `mutable-unit-struct-borrow-11267.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Empty`
- Trait declarations: `T`
- Fn declarations: `next`, `do_something_with`, `main`
- Impl declarations: `T<isize> for Empty`
- Exercised APIs and mechanisms: stdout output.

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
