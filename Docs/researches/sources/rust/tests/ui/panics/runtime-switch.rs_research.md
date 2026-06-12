# Research: sources/rust/tests/ui/panics/runtime-switch.rs

## Purpose

`sources/rust/tests/ui/panics/runtime-switch.rs` is a Rust UI/runtime test for panic behavior, hooks, payloads, unwinding, and diagnostics. As a run-fail execution test, `runtime-switch.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `compile-flags`, `run-fail`, `edition`, `feature(`, and `Result`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `main`.

Important attributes are `feature(panic_backtrace_config)`.

Semantic focus terms are `test`, `compile-flags`, `run-fail`, `edition`, `feature(`, and `Result`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. The resulting compiletest mode is a run-fail execution test.

## Dependencies

This test depends on harness configuration `edition:2015..2021`, `compile-flags: -O`, `compile-flags:-Cstrip=none`, `compile-flags: -Cdebuginfo=0`, `ignore-msvc see #62897 and `backtrace-debuginfo.rs` test`, `ignore-android FIXME #17520`, `ignore-openbsd no support for libbacktrace without filename`, `ignore-wasm no backtrace support`, `ignore-fuchsia Backtrace not symbolized`, and `needs-subprocess`.

## Integration Points

It integrates with libstd panic hooks, unwinding/abort behavior, test harness expectations, and panic message formatting. Because this is executed by compiletest, runtime stdout/stderr, exit status, and panic behavior are also integration points.

## Risks

Key risks are panic output, hooks, backtraces, and abort-vs-unwind behavior are sensitive to environment and target defaults; target filters in compiletest directives must stay aligned with platform support; unstable feature gates may be renamed, stabilized, or removed.

## Test/Build Signals

Compiletest directives include `edition:2015..2021`; `compile-flags: -O`; `compile-flags:-Cstrip=none`; `run-fail`; `check-run-results`; `exec-env:RUST_BACKTRACE=0`; `compile-flags: -Cdebuginfo=0`; `normalize-stderr: "begin_panic::<&str>" -> "begin_panic"`; `normalize-stderr: " begin_panic<&str>" -> " std::panicking::begin_panic"`; `normalize-stderr: "\n +at [^\n]+" -> ""`; `ignore-msvc see #62897 and `backtrace-debuginfo.rs` test`; `ignore-android FIXME #17520`. Useful signals: compiletest should classify this as a run-fail execution test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; runtime exit status and stderr/stdout behavior are validation signals.
