# Research: sources/rust/tests/ui/suggestions/crate-or-module-typo.rs

## Purpose

`sources/rust/tests/ui/suggestions/crate-or-module-typo.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a compile-fail diagnostic test, directives: edition:2018, key declarations include struct Foo, fn bar and keeps the compiler behavior around `crate-or-module-typo.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Foo`
- Fn declarations: `bar`, `baz`, `main`
- Imported or linked items: `use st::cell::Cell; //~ ERROR cannot find module or crate `st``, `mod bar {`, `use bas::bar; //~ ERROR unresolved import `bas``
- Exercised APIs and mechanisms: interior mutability via Cell.
- Diagnostic anchors: 3 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

## Dependencies

- Source-level dependencies: `use st::cell::Cell; //~ ERROR cannot find module or crate `st``, `mod bar {`, `use bas::bar; //~ ERROR unresolved import `bas``

## Integration Points

- Located under `tests/ui/suggestions`, so it is consumed by rustc compiletest as part of the UI suite for diagnostic suggestion behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Suggestion tests are brittle around applicability, multipart suggestions, and macro/span hygiene.

## Test and Build Signals

- Compiletest directives: edition:2018
- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `3` `//~` annotation(s), including `ERROR cannot find module or crate 'st'`, `ERROR cannot find module or crate 'bar'`, and `ERROR unresolved import 'bas'`.
