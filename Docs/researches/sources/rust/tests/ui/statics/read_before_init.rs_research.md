# Research: sources/rust/tests/ui/statics/read_before_init.rs

## Purpose

`sources/rust/tests/ui/statics/read_before_init.rs` is a Rust UI-test source file for static item semantics. It acts as a compile-fail diagnostic test, source note: ! This test checks the one code path that does not go through ! the regular CTFE memory access (as an optimization). We forgot, key declarations include static X, const fn, fn foo and keeps the compiler behavior around `read_before_init.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Static declarations: `X`, `Y`
- Const declarations: `fn`
- Fn declarations: `foo`, `main`
- Imported or linked items: `use std::mem::MaybeUninit`
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Unsafe blocks or items deliberately enter raw-pointer, mutable-static, FFI, or unchecked-operation territory.

## Dependencies

- Source-level dependencies: `use std::mem::MaybeUninit`

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- The source deliberately touches unsafe or raw-memory behavior; changes must preserve whether undefined behavior is being rejected, linted, or only compiled.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `^ ERROR: encountered static that tried to access itself during initialization`.
