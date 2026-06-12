# Research: sources/rust/tests/ui/statics/static-in-method-cannot-use-self.rs

## Purpose

`sources/rust/tests/ui/statics/static-in-method-cannot-use-self.rs` is a Rust UI-test source file for static item semantics. It acts as a compile-fail diagnostic test, source note: ! Regression test for https://github.com/rust-lang/rust/issues/3668 !, key declarations include static childVal, struct P, trait PTrait, fn getChildOption and keeps the compiler behavior around `static-in-method-cannot-use-self.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `P`
- Trait declarations: `PTrait`
- Static declarations: `childVal`
- Fn declarations: `getChildOption`, `main`
- Impl declarations: `PTrait for P`
- Exercised APIs and mechanisms: panic path.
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

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `^ ERROR attempt to use a non-constant value in a constant`.
