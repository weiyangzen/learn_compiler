# Research: sources/rust/tests/ui/statics/missing_lifetime.rs

## Purpose

`sources/rust/tests/ui/statics/missing_lifetime.rs` is a Rust UI-test source file for static item semantics. It acts as a compile-fail diagnostic test, source note: ! This test checks that we taint typeck results when there are ! error lifetimes, even though typeck doesn't actually care about lifetimes., key declarations include static MAP, struct Slice, fn main and keeps the compiler behavior around `missing_lifetime.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Slice`
- Static declarations: `MAP`
- Fn declarations: `main`
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `^ ERROR undeclared lifetime`.
