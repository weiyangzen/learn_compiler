# Research: sources/rust/tests/ui/parser/issues/issue-87217-keyword-order/wrong-unsafe.rs

## Purpose

`sources/rust/tests/ui/parser/issues/issue-87217-keyword-order/wrong-unsafe.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `wrong-unsafe.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `edition`, `allow(`, `unsafe`, and `parser recovery`; inline expected diagnostics for ERROR, NOTE, HELP, SUGGESTION; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `test`, and `main`.

Important attributes are `allow(missing_abi)`.

Semantic focus terms are `test`, `edition`, `allow(`, `unsafe`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `expected `fn`, found keyword `unsafe``, `expected `fn``, and ``unsafe` must come before `extern``. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on harness configuration `edition:2018`; the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

Compiletest directives include `edition:2018`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 5 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
