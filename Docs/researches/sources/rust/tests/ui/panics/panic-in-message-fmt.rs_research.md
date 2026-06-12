# Research: sources/rust/tests/ui/panics/panic-in-message-fmt.rs

## Purpose

`sources/rust/tests/ui/panics/panic-in-message-fmt.rs` is a Rust UI/runtime test for panic behavior, hooks, payloads, unwinding, and diagnostics. As a default UI compile test, `panic-in-message-fmt.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `Result`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `fmt`, and `main`; structs: `MyStruct`.

Imports include `std::fmt::{Display, self}`.

Semantic focus terms are `Result`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. The resulting compiletest mode is a default UI compile test.

## Dependencies

This test depends on standard or crate imports `std::fmt::{Display, self}`; harness configuration `ignore-emscripten "RuntimeError" junk in output`.

## Integration Points

It integrates with libstd panic hooks, unwinding/abort behavior, test harness expectations, and panic message formatting.

## Risks

Key risks are panic output, hooks, backtraces, and abort-vs-unwind behavior are sensitive to environment and target defaults; target filters in compiletest directives must stay aligned with platform support.

## Test/Build Signals

Compiletest directives include `run-crash`; `exec-env:RUST_BACKTRACE=0`; `check-run-results`; `error-pattern: panicked while processing panic`; `normalize-stderr: "\n +[0-9]+:[^\n]+" -> ""`; `normalize-stderr: "\n +at [^\n]+" -> ""`; `normalize-stderr: "(core/src/panicking\.rs):[0-9]+:[0-9]+" -> "$1:$$LINE:$$COL"`; `ignore-emscripten "RuntimeError" junk in output`. Useful signals: compiletest should classify this as a default UI compile test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; error-pattern matching is part of the expected stderr contract.
