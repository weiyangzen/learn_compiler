# Research: sources/rust/tests/ui/panics/nested_panic_caught.rs

## Purpose

`sources/rust/tests/ui/panics/nested_panic_caught.rs` is a Rust UI/runtime test for panic behavior, hooks, payloads, unwinding, and diagnostics. As a run-pass execution test, `nested_panic_caught.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `catch_unwind`, `unwind`, and `run-pass`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `double`, `drop`, and `main`; structs: `Double`.

Imports include `std::panic::catch_unwind`.

Semantic focus terms are `catch_unwind`, `unwind`, and `run-pass`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. The resulting compiletest mode is a run-pass execution test.

## Dependencies

This test depends on standard or crate imports `std::panic::catch_unwind`; harness configuration `needs-unwind`; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with libstd panic hooks, unwinding/abort behavior, test harness expectations, and panic message formatting. Because this is executed by compiletest, runtime stdout/stderr, exit status, and panic behavior are also integration points.

## Risks

Key risks are panic output, hooks, backtraces, and abort-vs-unwind behavior are sensitive to environment and target defaults; target filters in compiletest directives must stay aligned with platform support.

## Test/Build Signals

Compiletest directives include `run-pass`; `needs-unwind`. Useful signals: compiletest should classify this as a run-pass execution test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; runtime exit status and stderr/stdout behavior are validation signals.
