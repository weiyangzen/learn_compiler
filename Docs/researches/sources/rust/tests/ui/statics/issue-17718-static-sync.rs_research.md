# Research: sources/rust/tests/ui/statics/issue-17718-static-sync.rs

## Purpose

`sources/rust/tests/ui/statics/issue-17718-static-sync.rs` is a Rust UI-test source file for static item semantics. It acts as a compile-fail diagnostic test, key declarations include static FOO, struct Foo, fn main and keeps the compiler behavior around `issue-17718-static-sync.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Foo`
- Static declarations: `FOO`, `BAR`
- Fn declarations: `main`
- Impl declarations: `!Sync for Foo`
- Imported or linked items: `use std::marker::Sync`
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Crate attributes: `#![feature(negative_impls)]`
- Source-level dependencies: `use std::marker::Sync`

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Threading behavior is timing- and scheduler-sensitive, so the test should avoid depending on precise wakeup order beyond the asserted contract.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `^ ERROR: 'Foo' cannot be shared between threads safely [E0277]`.
