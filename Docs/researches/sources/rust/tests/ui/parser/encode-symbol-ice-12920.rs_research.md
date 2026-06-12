# Research: sources/rust/tests/ui/parser/encode-symbol-ice-12920.rs

## Purpose

`sources/rust/tests/ui/parser/encode-symbol-ice-12920.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a run-fail execution test, `encode-symbol-ice-12920.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `run-fail`, and `parser recovery`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `main`.

Semantic focus terms are `test`, `run-fail`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. The resulting compiletest mode is a run-fail execution test.

## Dependencies

This test depends on harness configuration `needs-subprocess`; the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest. Because this is executed by compiletest, runtime stdout/stderr, exit status, and panic behavior are also integration points.

## Risks

Key risks are parser recovery changes can move errors between tokens or suppress later diagnostics; target filters in compiletest directives must stay aligned with platform support.

## Test/Build Signals

Compiletest directives include `Regression test for https://github.com/rust-lang/rust/issues/12920`; `run-fail`; `error-pattern:explicit panic`; `needs-subprocess`. Useful signals: compiletest should classify this as a run-fail execution test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; error-pattern matching is part of the expected stderr contract; the relevant `.stderr` normalization should remain stable for parser wording and spans; runtime exit status and stderr/stdout behavior are validation signals.
