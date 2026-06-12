# Research: sources/rust/tests/ui/structs/manual-default-impl-could-be-derived.rs

## Purpose

`sources/rust/tests/ui/structs/manual-default-impl-could-be-derived.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, source note: Warn when we encounter a manual `Default` impl that could be derived. Restricted only to types using `default_field_values`., key declarations include const fn, struct S, fn s and keeps the compiler behavior around `manual-default-impl-could-be-derived.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `S`, `A`, `B`, `C`, `D`, `E`, `E2`, `F`, `G`, `H`, `I`, `M`, `N`, `O`
- Const declarations: `fn`, `N_CONST`
- Fn declarations: `s`, `default`, `i`, `g_const`, `i_const`, `main`
- Impl declarations: `Default for A`, `Default for B`, `Default for C`, `Default for D`, `Default for E`, `Default for E2`, `Default for F`, `Default for G`, `Default for H`, `Default for M`, `Default for O`
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Crate attributes: `#![feature(default_field_values)]`, `#![allow(dead_code)]`, `#![deny(default_overrides_default_fields)]`

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `ERROR default_overrides_default_fields`.
