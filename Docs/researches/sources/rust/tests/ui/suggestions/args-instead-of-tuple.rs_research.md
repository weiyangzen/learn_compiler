# Research: sources/rust/tests/ui/suggestions/args-instead-of-tuple.rs

## Purpose

`sources/rust/tests/ui/suggestions/args-instead-of-tuple.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a compile-fail diagnostic test, directives: run-rustfix, source note: Test suggesting tuples where bare arguments may have been passed See issue #86481 for details., key declarations include fn main and keeps the compiler behavior around `args-instead-of-tuple.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Fn declarations: `main`, `two_ints`, `with_generic`
- Diagnostic anchors: 5 embedded expectation marker(s) document compile-time failures or suggestions.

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
- Expected diagnostics are embedded with `5` `//~` annotation(s), including `^ ERROR enum variant takes 1 argument but 2 arguments were supplied`, `^ ERROR enum variant takes 1 argument but 3 arguments were supplied`, `^ ERROR enum variant takes 1 argument but 0 arguments were supplied`, and `^ ERROR mismatched types`.
