# Research: sources/rust/tests/ui/statics/static-cannot-use-local-variable.rs

## Purpose

`sources/rust/tests/ui/statics/static-cannot-use-local-variable.rs` is a Rust UI-test source file for static item semantics. It acts as a compile-fail diagnostic test, directives: run-rustfix, source note: ! Regression test for https://github.com/rust-lang/rust/issues/3521 !, key declarations include static y, fn main and keeps the compiler behavior around `static-cannot-use-local-variable.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Static declarations: `y`
- Fn declarations: `main`
- Exercised APIs and mechanisms: stdout output.
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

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

- Compiletest directives: run-rustfix
- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `^ ERROR attempt to use a non-constant value in a constant`.
