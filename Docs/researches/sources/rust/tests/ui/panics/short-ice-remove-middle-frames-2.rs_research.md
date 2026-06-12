# Research: sources/rust/tests/ui/panics/short-ice-remove-middle-frames-2.rs

## Purpose

`sources/rust/tests/ui/panics/short-ice-remove-middle-frames-2.rs` is a Rust UI/runtime test for panic behavior, hooks, payloads, unwinding, and diagnostics. As a run-fail execution test, `short-ice-remove-middle-frames-2.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `unwind`, `test`, `compile-flags`, `run-fail`, `edition`, and `Box`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `__rust_begin_short_backtrace`, `__rust_end_short_backtrace`, `first`, `second`, `third`, `fourth`, `fifth`, `sixth`, `seven`, and `eight`.

Important attributes are `inline(never)`.

Semantic focus terms are `unwind`, `test`, `compile-flags`, `run-fail`, `edition`, `Box`, and `Result`.

## Control Flow

rustc parses and type-checks the top-level item set, with helper functions such as `__rust_begin_short_backtrace`, `__rust_end_short_backtrace`, `first`, `second`, `third`, and `fourth` supplying the interesting bodies. The resulting compiletest mode is a run-fail execution test.

## Dependencies

This test depends on harness configuration `edition:2015..2021`, `compile-flags:-Cstrip=none`, `needs-unwind`, `ignore-android FIXME #17520`, `ignore-openbsd no support for libbacktrace without filename`, `ignore-sgx Backtraces not symbolized`, `ignore-fuchsia Backtraces not symbolized`, and `ignore-msvc the `__rust_{begin,end}_short_backtrace` symbols aren't reliable.`; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with libstd panic hooks, unwinding/abort behavior, test harness expectations, and panic message formatting. Because this is executed by compiletest, runtime stdout/stderr, exit status, and panic behavior are also integration points.

## Risks

Key risks are panic output, hooks, backtraces, and abort-vs-unwind behavior are sensitive to environment and target defaults; target filters in compiletest directives must stay aligned with platform support.

## Test/Build Signals

Compiletest directives include `edition:2015..2021`; `compile-flags:-Cstrip=none`; `run-fail`; `check-run-results`; `exec-env:RUST_BACKTRACE=1`; `needs-unwind`; `ignore-android FIXME #17520`; `ignore-openbsd no support for libbacktrace without filename`; `ignore-sgx Backtraces not symbolized`; `ignore-fuchsia Backtraces not symbolized`; `ignore-msvc the `__rust_{begin,end}_short_backtrace` symbols aren't reliable.`; `normalize-stderr: "begin_panic::<&str>" -> "begin_panic"`. Useful signals: compiletest should classify this as a run-fail execution test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; runtime exit status and stderr/stdout behavior are validation signals.
