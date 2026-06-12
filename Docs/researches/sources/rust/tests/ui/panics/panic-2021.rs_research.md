# Research: sources/rust/tests/ui/panics/panic-2021.rs

## Purpose

`sources/rust/tests/ui/panics/panic-2021.rs` is a Rust UI/runtime test for panic behavior, hooks, payloads, unwinding, and diagnostics. As a compile-fail diagnostic test, `panic-2021.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `edition`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `main`.

Semantic focus terms are `edition`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `format argument must be a string literal`, and `1 positional argument in format string`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on harness configuration `edition:2021`.

## Integration Points

It integrates with libstd panic hooks, unwinding/abort behavior, test harness expectations, and panic message formatting.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; panic output, hooks, backtraces, and abort-vs-unwind behavior are sensitive to environment and target defaults.

## Test/Build Signals

Compiletest directives include `edition:2021`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 5 inline diagnostic annotation(s) should continue to match rustc output.
