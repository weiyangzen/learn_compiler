# Research: sources/rust/tests/ui/str/str-add-operator.rs

## Purpose

`sources/rust/tests/ui/str/str-add-operator.rs` is a Rust UI-test source file for string and str behavior. It acts as a compile-fail diagnostic test, source note: ! regression test for issue #47377, #47380 ignore-tidy-tab, key declarations include fn main and keeps the compiler behavior around `str-add-operator.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Fn declarations: `main`
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/str`, so it is consumed by rustc compiletest as part of the UI suite for string and str behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `^ ERROR E0369`.
