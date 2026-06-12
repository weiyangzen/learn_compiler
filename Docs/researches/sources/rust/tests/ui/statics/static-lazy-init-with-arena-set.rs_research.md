# Research: sources/rust/tests/ui/statics/static-lazy-init-with-arena-set.rs

## Purpose

`sources/rust/tests/ui/statics/static-lazy-init-with-arena-set.rs` is a Rust UI-test source file for static item semantics. It acts as a run-pass execution test, directives: run-pass, source note: ! Regression test for https://github.com/rust-lang/rust/issues/39367 !, key declarations include static Z, struct ArenaSet, fn arena and keeps the compiler behavior around `static-lazy-init-with-arena-set.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `ArenaSet`
- Static declarations: `Z`, `DATA`, `ONCE`
- Fn declarations: `arena`, `__static_ref_initialize`, `require_sync`, `__stability`, `main`
- Imported or linked items: `use std::ops::Deref`, `use std::sync::Once`, `use std::mem::transmute`
- Exercised APIs and mechanisms: runtime equality assertions, runtime assertions, mutable static.
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values. Unsafe blocks or items deliberately enter raw-pointer, mutable-static, FFI, or unchecked-operation territory.

## Dependencies

- Source-level dependencies: `use std::ops::Deref`, `use std::sync::Once`, `use std::mem::transmute`

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- The source deliberately touches unsafe or raw-memory behavior; changes must preserve whether undefined behavior is being rejected, linted, or only compiled.

## Test and Build Signals

- Compiletest directives: run-pass
- Expected mode: run-pass execution test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `^ WARN creating a shared reference to mutable static [static_mut_refs]`.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
