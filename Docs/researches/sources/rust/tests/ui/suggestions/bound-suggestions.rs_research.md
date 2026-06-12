# Research: sources/rust/tests/ui/suggestions/bound-suggestions.rs

## Purpose

`sources/rust/tests/ui/suggestions/bound-suggestions.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a compile-fail diagnostic test, directives: run-rustfix, key declarations include const SIZE, trait Foo, fn test_impl and keeps the compiler behavior around `bound-suggestions.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Trait declarations: `Foo`, `Bar`, `Baz`, `Qux`, `Bat`
- Const declarations: `SIZE`
- Fn declarations: `test_impl`, `test_no_bounds`, `test_one_bound`, `test_no_bounds_where`, `test_one_bound_where`, `test_many_bounds_where`, `main`
- Imported or linked items: `use std::fmt::Debug`
- Exercised APIs and mechanisms: stdout output.
- Diagnostic anchors: 2 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Source-level dependencies: `use std::fmt::Debug`

## Integration Points

- Located under `tests/ui/suggestions`, so it is consumed by rustc compiletest as part of the UI suite for diagnostic suggestion behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Layout-sensitive checks can regress on representation, padding, niche optimization, or target alignment assumptions.
- Suggestion tests are brittle around applicability, multipart suggestions, and macro/span hygiene.

## Test and Build Signals

- Compiletest directives: run-rustfix
- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `2` `//~` annotation(s), including `^ ERROR doesn't implement`, and `^ ERROR the size for values of type 'Self' cannot be known at compilation time`.
