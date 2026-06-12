# Research: sources/rust/tests/ui/structs-enums/struct-enum-ignoring-field-with-underscore.rs

## Purpose

`sources/rust/tests/ui/structs-enums/struct-enum-ignoring-field-with-underscore.rs` is a Rust UI-test source file for struct and enum language behavior. It acts as a compile-fail diagnostic test, key declarations include enum Foo, fn main and keeps the compiler behavior around `struct-enum-ignoring-field-with-underscore.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Enum declarations: `Foo`
- Fn declarations: `main`
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Pattern matching branches are used to exercise enum/struct destructuring and move/borrow behavior.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/structs-enums`, so it is consumed by rustc compiletest as part of the UI suite for struct and enum language behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `^ ERROR expected field pattern, found '_'`.
