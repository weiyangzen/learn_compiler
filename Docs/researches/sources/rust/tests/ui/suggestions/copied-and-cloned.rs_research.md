# Research: sources/rust/tests/ui/suggestions/copied-and-cloned.rs

## Purpose

`sources/rust/tests/ui/suggestions/copied-and-cloned.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a compile-fail diagnostic test, directives: run-rustfix, key declarations include struct Issue114925, fn expect and keeps the compiler behavior around `copied-and-cloned.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Issue114925`
- Fn declarations: `expect`, `issue_114925`, `main`
- Exercised APIs and mechanisms: stdout output.
- Diagnostic anchors: 5 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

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
- Expected diagnostics are embedded with `5` `//~` annotation(s), including `^ ERROR mismatched types`, `| HELP use 'Option::cloned' to clone the value inside the 'Option'`, `| HELP use 'Option::copied' to copy the value inside the 'Option'`, and `| HELP use 'Result::copied' to copy the value inside the 'Result'`.
