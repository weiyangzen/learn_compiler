# Research: sources/rust/tests/ui/statics/static-ref-deref-non-const-trait.rs

## Purpose

`sources/rust/tests/ui/statics/static-ref-deref-non-const-trait.rs` is a Rust UI-test source file for static item semantics. It acts as a compile-fail diagnostic test, source note: ! Regression test for https://github.com/rust-lang/rust/issues/25901 !, key declarations include static S, struct A, fn deref and keeps the compiler behavior around `static-ref-deref-non-const-trait.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `A`, `B`
- Type declarations: `Target`
- Static declarations: `S`, `B_`
- Fn declarations: `deref`, `main`
- Impl declarations: `Deref for A`
- Imported or linked items: `use std::ops::Deref`
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Source-level dependencies: `use std::ops::Deref`

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `^ ERROR cannot perform non-const deref coercion`.
