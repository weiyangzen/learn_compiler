# Research: sources/rust/tests/ui/panics/abort-on-panic.rs

## Purpose

`sources/rust/tests/ui/panics/abort-on-panic.rs` is a Rust UI/runtime test for panic behavior, hooks, payloads, unwinding, and diagnostics. As a run-pass execution test, `abort-on-panic.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `catch_unwind`, `always_abort`, `abort`, `unwind`, `test`, and `compile-flags`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `panic_in_ffi`, `should_have_aborted`, `bomb_out_but_not_abort`, `test`, `test_always_abort`, `test_always_abort_thread`, and `main`.

Important attributes are `allow(unused_must_use)`, and `feature(panic_always_abort)`.

Imports include `std::io`, `std::io::prelude::*`, `std::process::{exit, Command, Stdio}`, `std::sync::{Arc, Barrier}`, `std::thread`, and `std::{env, panic}`.

Semantic focus terms are `catch_unwind`, `always_abort`, `abort`, `unwind`, `test`, `compile-flags`, `run-pass`, `feature(`, `allow(`, and `Vec`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. The resulting compiletest mode is a run-pass execution test.

## Dependencies

This test depends on standard or crate imports `std::io`, `std::io::prelude::*`, `std::process::{exit, Command, Stdio}`, `std::sync::{Arc, Barrier}`, `std::thread`, and `std::{env, panic}`; harness configuration `ignore-compare-mode-next-solver (explicit revisions)`, `[next] compile-flags: -Znext-solver`, and `needs-subprocess`; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with libstd panic hooks, unwinding/abort behavior, test harness expectations, and panic message formatting. Because this is executed by compiletest, runtime stdout/stderr, exit status, and panic behavior are also integration points.

## Risks

Key risks are panic output, hooks, backtraces, and abort-vs-unwind behavior are sensitive to environment and target defaults; target filters in compiletest directives must stay aligned with platform support; unstable feature gates may be renamed, stabilized, or removed.

## Test/Build Signals

Compiletest directives include `run-pass`; `revisions: current next`; `ignore-compare-mode-next-solver (explicit revisions)`; `[next] compile-flags: -Znext-solver`; `needs-subprocess`. Useful signals: compiletest should classify this as a run-pass execution test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; runtime exit status and stderr/stdout behavior are validation signals.
