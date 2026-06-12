# Research: sources/rust/tests/ui/statics/static-mut-borrow-of-temporary.rs

## Purpose

`sources/rust/tests/ui/statics/static-mut-borrow-of-temporary.rs` is a Rust UI-test source file for static item semantics. It acts as a compile-fail diagnostic test, source note: ! Regression test for https://github.com/rust-lang/rust/issues/46604 !, key declarations include static buf, fn write and keeps the compiler behavior around `static-mut-borrow-of-temporary.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Static declarations: `buf`
- Fn declarations: `write`, `main`
- Diagnostic anchors: 2 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `2` `//~` annotation(s), including `ERROR mutable borrows of temporaries`, and `ERROR E0594`.
