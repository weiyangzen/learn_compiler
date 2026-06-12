# Research: sources/rust/tests/ui/statics/nested_thread_local.rs

## Purpose

`sources/rust/tests/ui/statics/nested_thread_local.rs` is a Rust UI-test source file for static item semantics. It acts as a compile-fail diagnostic test, source note: Check that we forbid nested statics in `thread_local` statics., key declarations include static FOO, fn main and keeps the compiler behavior around `nested_thread_local.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Static declarations: `FOO`
- Fn declarations: `main`
- Exercised APIs and mechanisms: mutable static.
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

## Dependencies

- Crate attributes: `#![feature(thread_local)]`

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- The source deliberately touches unsafe or raw-memory behavior; changes must preserve whether undefined behavior is being rejected, linted, or only compiled.
- Threading behavior is timing- and scheduler-sensitive, so the test should avoid depending on precise wakeup order beyond the asserted contract.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `^ ERROR: does not support implicit nested statics`.
