# Research: sources/rust/tests/ui/structs/struct-variant-privacy.rs

## Purpose

`sources/rust/tests/ui/structs/struct-variant-privacy.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, key declarations include enum Bar, fn f and keeps the compiler behavior around `struct-variant-privacy.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Enum declarations: `Bar`
- Fn declarations: `f`, `main`
- Imported or linked items: `mod foo {`
- Diagnostic anchors: 2 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Pattern matching branches are used to exercise enum/struct destructuring and move/borrow behavior.

## Dependencies

- Source-level dependencies: `mod foo {`

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `2` `//~` annotation(s), including `^ ERROR enum 'Bar' is private`, and `ERROR enum 'Bar' is private`.
