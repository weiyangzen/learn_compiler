# Research: sources/rust/tests/ui/panics/panic-main.rs

## Purpose

`sources/rust/tests/ui/panics/panic-main.rs` is a Rust UI/runtime test for panic behavior, hooks, payloads, unwinding, and diagnostics. As a run-fail execution test, `panic-main.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `abort`, `unwind`, `compile-flags`, and `run-fail`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `main`.

Semantic focus terms are `abort`, `unwind`, `compile-flags`, and `run-fail`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. The resulting compiletest mode is a run-fail execution test.

## Dependencies

This test depends on harness configuration `[abort-zero] compile-flags: -Cpanic=abort`, `[abort-one] compile-flags: -Cpanic=abort`, `[abort-full] compile-flags: -Cpanic=abort`, `[unwind-zero] compile-flags: -Cpanic=unwind`, `[unwind-zero] needs-unwind`, `[unwind-one] compile-flags: -Cpanic=unwind`, `[unwind-one] needs-unwind`, `[unwind-full] compile-flags: -Cpanic=unwind`, `[unwind-full] needs-unwind`, and `needs-subprocess`; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with libstd panic hooks, unwinding/abort behavior, test harness expectations, and panic message formatting. Because this is executed by compiletest, runtime stdout/stderr, exit status, and panic behavior are also integration points.

## Risks

Key risks are panic output, hooks, backtraces, and abort-vs-unwind behavior are sensitive to environment and target defaults; target filters in compiletest directives must stay aligned with platform support.

## Test/Build Signals

Compiletest directives include `revisions: default abort-zero abort-one abort-full unwind-zero unwind-one unwind-full`; `[default] run-fail`; `[abort-zero] compile-flags: -Cpanic=abort`; `[abort-zero] no-prefer-dynamic`; `[abort-zero] exec-env:RUST_BACKTRACE=0`; `[abort-zero] run-crash`; `[abort-one] compile-flags: -Cpanic=abort`; `[abort-one] no-prefer-dynamic`; `[abort-one] exec-env:RUST_BACKTRACE=1`; `[abort-one] run-crash`; `[abort-full] compile-flags: -Cpanic=abort`; `[abort-full] no-prefer-dynamic`. Useful signals: compiletest should classify this as a run-fail execution test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; error-pattern matching is part of the expected stderr contract; runtime exit status and stderr/stdout behavior are validation signals.
