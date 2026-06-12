# Research: sources/rust/tests/ui/structs/tuple-struct-field-naming-47073.rs

## Purpose

`sources/rust/tests/ui/structs/tuple-struct-field-naming-47073.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, source note: https://github.com/rust-lang/rust/issues/47073, key declarations include struct Verdict, fn main and keeps the compiler behavior around `tuple-struct-field-naming-47073.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Verdict`
- Type declarations: `Guilty`, `FineDollars`
- Fn declarations: `main`
- Diagnostic anchors: 2 embedded expectation marker(s) document compile-time failures or suggestions.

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
- Expected diagnostics are embedded with `2` `//~` annotation(s), including `^ ERROR no field '00' on type 'Verdict'`, and `^ ERROR no field '001' on type 'Verdict'`.
