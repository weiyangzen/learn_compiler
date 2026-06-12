# Research: sources/rust/tests/ui/structs/ident-from-macro-expansion.rs

## Purpose

`sources/rust/tests/ui/structs/ident-from-macro-expansion.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, key declarations include struct Foo, fn main, macro access and keeps the compiler behavior around `ident-from-macro-expansion.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Foo`, `Inner`
- Fn declarations: `main`
- Macro declarations: `access`
- Exercised APIs and mechanisms: macro definitions.
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Macro expansion is part of the path through `access`, so both the expanded code and span reporting matter. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `^ ERROR no field 'y' on type 'Foo'`.
