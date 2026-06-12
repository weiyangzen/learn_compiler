# Research: sources/rust/tests/ui/panics/panic-abort-backtrace-without-debuginfo.rs

## Purpose

`sources/rust/tests/ui/panics/panic-abort-backtrace-without-debuginfo.rs` is a Rust UI/runtime test for panic behavior, hooks, payloads, unwinding, and diagnostics. As a run-pass execution test, `panic-abort-backtrace-without-debuginfo.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `abort`, `unwind`, `test`, `compile-flags`, `run-pass`, and `Vec`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `this_function_must_be_in_the_backtrace`, `and_this_function_too`, `run_test`, `assert`, and `main`; statics: `FN_1`, and `FN_2`.

Semantic focus terms are `abort`, `unwind`, `test`, `compile-flags`, `run-pass`, and `Vec`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. The resulting compiletest mode is a run-pass execution test.

## Dependencies

This test depends on harness configuration `needs-subprocess`, `compile-flags: -C panic=abort -C opt-level=0 -C debuginfo=0`, `ignore-apple`, `ignore-arm-unknown-linux-gnueabihf FIXME(#146996) Try removing this once #146996 has been fixed.`, `ignore-msvc Backtraces on Windows requires debuginfo which we can't use here`, and `ignore-backends: gcc`; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with libstd panic hooks, unwinding/abort behavior, test harness expectations, and panic message formatting. Because this is executed by compiletest, runtime stdout/stderr, exit status, and panic behavior are also integration points.

## Risks

Key risks are panic output, hooks, backtraces, and abort-vs-unwind behavior are sensitive to environment and target defaults; target filters in compiletest directives must stay aligned with platform support.

## Test/Build Signals

Compiletest directives include `Test that with `-C panic=abort` the backtrace is not cut off by default`; `(i.e. without using `-C force-unwind-tables=yes`) by ensuring that our own`; `functions are in the backtrace. If we just check one function it might be`; `the last function, so make sure the backtrace can continue by checking for`; `two functions. Regression test for`; `<https://github.com/rust-lang/rust/issues/81902>.`; `run-pass`; `needs-subprocess`; `compile-flags: -C panic=abort -C opt-level=0 -C debuginfo=0`; `no-prefer-dynamic`; `ignore-apple`; `ignore-arm-unknown-linux-gnueabihf FIXME(#146996) Try removing this once #146996 has been fixed.`. Useful signals: compiletest should classify this as a run-pass execution test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; runtime exit status and stderr/stdout behavior are validation signals.
