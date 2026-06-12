# Research: sources/rust/tests/ui/statics/uninhabited-static.rs

## Purpose

`sources/rust/tests/ui/statics/uninhabited-static.rs` is a Rust UI-test source file for static item semantics. It acts as a compile-fail diagnostic test, key declarations include static VOID, enum Void, fn main and keeps the compiler behavior around `uninhabited-static.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Enum declarations: `Void`
- Static declarations: `VOID`, `NEVER`, `VOID2`, `NEVER2`
- Fn declarations: `main`
- Diagnostic anchors: 3 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Unsafe blocks or items deliberately enter raw-pointer, mutable-static, FFI, or unchecked-operation territory.

## Dependencies

- Crate attributes: `#![feature(never_type)]`

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- The source deliberately touches unsafe or raw-memory behavior; changes must preserve whether undefined behavior is being rejected, linted, or only compiled.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `3` `//~` annotation(s), including `ERROR static of uninhabited type`, `| WARN: previously accepted`, and `| ERROR value of uninhabited type 'Void'`.
