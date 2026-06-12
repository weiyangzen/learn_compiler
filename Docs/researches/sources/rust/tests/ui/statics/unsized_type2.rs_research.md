# Research: sources/rust/tests/ui/statics/unsized_type2.rs

## Purpose

`sources/rust/tests/ui/statics/unsized_type2.rs` is a Rust UI-test source file for static item semantics. It acts as a compile-fail diagnostic test, source note: ! This test used to actually start evaluating the static even though ! there were errors in typeck., key declarations include static WITH_ERROR, struct Foo, fn main and keeps the compiler behavior around `unsized_type2.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Foo`, `Bar`
- Static declarations: `WITH_ERROR`, `USE_WITH_ERROR`
- Fn declarations: `main`
- Diagnostic anchors: 3 embedded expectation marker(s) document compile-time failures or suggestions.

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
- Expected diagnostics are embedded with `3` `//~` annotation(s), including `^ ERROR the size for values of type 'str' cannot be known at compilation time`, `| ERROR the size for values of type 'str' cannot be known at compilation time`, and `| ERROR mismatched types`.
