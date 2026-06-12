# Research: sources/rust/tests/ui/stdlib-unit-tests/not-sync.rs

## Purpose

`sources/rust/tests/ui/stdlib-unit-tests/not-sync.rs` is a Rust UI-test source file for standard library unit-test coverage. It acts as a compile-fail diagnostic test, key declarations include fn test and keeps the compiler behavior around `not-sync.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Fn declarations: `test`, `main`
- Imported or linked items: `use std::cell::{Cell, RefCell}`, `use std::rc::{Rc, Weak}`, `use std::sync::mpsc::{Receiver, Sender}`
- Exercised APIs and mechanisms: interior mutability via Cell.
- Diagnostic anchors: 5 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

## Dependencies

- Source-level dependencies: `use std::cell::{Cell, RefCell}`, `use std::rc::{Rc, Weak}`, `use std::sync::mpsc::{Receiver, Sender}`

## Integration Points

- Located under `tests/ui/stdlib-unit-tests`, so it is consumed by rustc compiletest as part of the UI suite for standard library unit-test coverage.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Threading behavior is timing- and scheduler-sensitive, so the test should avoid depending on precise wakeup order beyond the asserted contract.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `5` `//~` annotation(s), including `^ ERROR 'Cell<i32>' cannot be shared between threads safely [E0277]`, `^ ERROR 'RefCell<i32>' cannot be shared between threads safely [E0277]`, `^ ERROR 'Rc<i32>' cannot be shared between threads safely [E0277]`, and `^ ERROR 'std::rc::Weak<i32>' cannot be shared between threads safely [E0277]`.
