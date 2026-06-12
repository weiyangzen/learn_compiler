# Research: sources/rust/tests/ui/panics/default-backtrace-ice.rs

## Purpose

`sources/rust/tests/ui/panics/default-backtrace-ice.rs` is a Rust UI/runtime test for panic behavior, hooks, payloads, unwinding, and diagnostics. As a compile-fail diagnostic test, `default-backtrace-ice.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, and `compile-flags`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `main`.

Semantic focus terms are `test`, and `compile-flags`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `cannot find value `missing_ident` in this scope`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on harness configuration `unset-rustc-env:RUST_BACKTRACE`, `compile-flags:-Z treat-err-as-bug=1`, and `ignore-msvc`.

## Integration Points

It integrates with libstd panic hooks, unwinding/abort behavior, test harness expectations, and panic message formatting.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; panic output, hooks, backtraces, and abort-vs-unwind behavior are sensitive to environment and target defaults; target filters in compiletest directives must stay aligned with platform support.

## Test/Build Signals

Compiletest directives include `unset-rustc-env:RUST_BACKTRACE`; `compile-flags:-Z treat-err-as-bug=1`; `failure-status:101`; `ignore-msvc`; `normalize-stderr: "note: .*" -> ""`; `normalize-stderr: "thread 'rustc' .*" -> ""`; `normalize-stderr: " +\d+:.*__rust_begin_short_backtrace.*" -> "(begin_short_backtrace)"`; `normalize-stderr: " +\d+:.*__rust_end_short_backtrace.*" -> "(end_short_backtrace)"`; `normalize-stderr: " +\d+:.*\n" -> ""`; `normalize-stderr: " +at .*\n" -> ""`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 1 inline diagnostic annotation(s) should continue to match rustc output.
