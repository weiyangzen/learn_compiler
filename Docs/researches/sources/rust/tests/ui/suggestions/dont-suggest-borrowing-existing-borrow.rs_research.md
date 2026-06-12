# Research: sources/rust/tests/ui/suggestions/dont-suggest-borrowing-existing-borrow.rs

## Purpose

`sources/rust/tests/ui/suggestions/dont-suggest-borrowing-existing-borrow.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a compile-fail diagnostic test, directives: run-rustfix, key declarations include struct S, trait Trait, fn foo and keeps the compiler behavior around `dont-suggest-borrowing-existing-borrow.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `S`
- Trait declarations: `Trait`, `Trait2`
- Fn declarations: `foo`, `bar`, `main`
- Impl declarations: `Trait for &mut S`, `Trait2 for &S`, `Trait2 for &mut S`
- Diagnostic anchors: 4 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/suggestions`, so it is consumed by rustc compiletest as part of the UI suite for diagnostic suggestion behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Suggestion tests are brittle around applicability, multipart suggestions, and macro/span hygiene.

## Test and Build Signals

- Compiletest directives: run-rustfix
- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `4` `//~` annotation(s), including `^ ERROR the trait bound 'str: From<_>' is not satisfied`, `| ERROR the size for values of type 'str' cannot be known at compilation time`, `^ ERROR the trait bound 'S: Trait' is not satisfied`, and `^ ERROR the trait bound 'S: Trait2' is not satisfied`.
