# Research: sources/rust/tests/ui/panics/panic-during-display-formatting.rs

## Purpose

`sources/rust/tests/ui/panics/panic-during-display-formatting.rs` is a Rust UI/runtime test for panic behavior, hooks, payloads, unwinding, and diagnostics. As a run-pass execution test, `panic-during-display-formatting.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `catch_unwind`, `unwind`, `run-pass`, `feature(`, `Vec`, and `Result`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `fmt`, and `main`; structs: `A`.

Important attributes are `feature(internal_output_capture)`.

Imports include `std::fmt`, `std::fmt::{Display, Formatter}`, `std::io::set_output_capture`, and `std::sync::{Arc, Mutex}`.

Semantic focus terms are `catch_unwind`, `unwind`, `run-pass`, `feature(`, `Vec`, and `Result`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. The resulting compiletest mode is a run-pass execution test.

## Dependencies

This test depends on standard or crate imports `std::fmt`, `std::fmt::{Display, Formatter}`, `std::io::set_output_capture`, and `std::sync::{Arc, Mutex}`; harness configuration `needs-unwind`; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with libstd panic hooks, unwinding/abort behavior, test harness expectations, and panic message formatting. Because this is executed by compiletest, runtime stdout/stderr, exit status, and panic behavior are also integration points.

## Risks

Key risks are panic output, hooks, backtraces, and abort-vs-unwind behavior are sensitive to environment and target defaults; target filters in compiletest directives must stay aligned with platform support; unstable feature gates may be renamed, stabilized, or removed.

## Test/Build Signals

Compiletest directives include `Check that panics in `Display::fmt` during printing are properly handled.`; `run-pass`; `needs-unwind`. Useful signals: compiletest should classify this as a run-pass execution test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; runtime exit status and stderr/stdout behavior are validation signals.
