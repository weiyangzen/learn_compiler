# Research: sources/rust/tests/ui/suggestions/const-pat-non-exaustive-let-new-var.rs

## Purpose

`sources/rust/tests/ui/suggestions/const-pat-non-exaustive-let-new-var.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a compile-fail diagnostic test, directives: dont-require-annotations: NOTE, key declarations include const A, fn main and keeps the compiler behavior around `const-pat-non-exaustive-let-new-var.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Const declarations: `A`
- Fn declarations: `main`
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

- Compiletest directives: dont-require-annotations: NOTE
- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `5` `//~` annotation(s), including `^ ERROR refutable pattern in local binding`, `| NOTE patterns 'i32::MIN..=1_i32' and '3_i32..=i32::MAX' not covered`, `| HELP introduce a variable instead`, and `| SUGGESTION A_var`.
