# Research: sources/rust/tests/ui/panics/fmt-only-once.rs

## Purpose

`sources/rust/tests/ui/panics/fmt-only-once.rs` is a Rust UI/runtime test for panic behavior, hooks, payloads, unwinding, and diagnostics. As a run-fail execution test, `fmt-only-once.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `run-fail`, and `Result`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `fmt`, and `main`; structs: `PrintOnFmt`.

Imports include `std::fmt`.

Semantic focus terms are `test`, `run-fail`, and `Result`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. The resulting compiletest mode is a run-fail execution test.

## Dependencies

This test depends on standard or crate imports `std::fmt`.

## Integration Points

It integrates with libstd panic hooks, unwinding/abort behavior, test harness expectations, and panic message formatting. Because this is executed by compiletest, runtime stdout/stderr, exit status, and panic behavior are also integration points.

## Risks

Key risks are panic output, hooks, backtraces, and abort-vs-unwind behavior are sensitive to environment and target defaults.

## Test/Build Signals

Compiletest directives include `run-fail`; `check-run-results`; `exec-env:RUST_BACKTRACE=0`. Useful signals: compiletest should classify this as a run-fail execution test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; runtime exit status and stderr/stdout behavior are validation signals.
