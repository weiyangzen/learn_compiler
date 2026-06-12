# Research: sources/rust/tests/ui/suggestions/dont-suggest-ref/move-into-closure.rs

## Purpose

`sources/rust/tests/ui/suggestions/dont-suggest-ref/move-into-closure.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a compile-fail diagnostic test, directives: edition:2015..2021, key declarations include struct X, enum Either, trait T, fn consume_fn and keeps the compiler behavior around `move-into-closure.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `X`, `Y`
- Enum declarations: `Either`
- Trait declarations: `T`
- Fn declarations: `consume_fn`, `consume_fnmut`, `method_consume_fn`, `main`, `move_into_fn`, `move_into_assoc_fn`, `move_into_method`, `move_into_fnmut`
- Impl declarations: `T for ()`
- Diagnostic anchors: 4 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Pattern matching branches are used to exercise enum/struct destructuring and move/borrow behavior. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/suggestions`, so it is consumed by rustc compiletest as part of the UI suite for diagnostic suggestion behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Suggestion tests are brittle around applicability, multipart suggestions, and macro/span hygiene.

## Test and Build Signals

- Compiletest directives: edition:2015..2021
- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `4` `//~` annotation(s), including `^ HELP 'Fn' and 'FnMut' closures`, `| HELP 'Fn' and 'FnMut' closures`, `^ ERROR cannot move`, and `| HELP consider borrowing here`.
