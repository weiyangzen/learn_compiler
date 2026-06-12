# Research: sources/rust/tests/ui/structs/struct-construct-with-call-issue-138931.rs

## Purpose

`sources/rust/tests/ui/structs/struct-construct-with-call-issue-138931.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, key declarations include struct PersonOnlyName, fn main and keeps the compiler behavior around `struct-construct-with-call-issue-138931.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `PersonOnlyName`, `PersonWithAge`
- Fn declarations: `main`
- Diagnostic anchors: 3 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `3` `//~` annotation(s), including `^ ERROR expected function, tuple struct or tuple variant, found struct 'PersonOnlyName' [E0423]`, `ERROR expected function, tuple struct or tuple variant, found struct 'PersonWithAge' [E0423]`, and `^ ERROR expected function, tuple struct or tuple variant, found struct 'PersonWithAge' [E0423]`.
