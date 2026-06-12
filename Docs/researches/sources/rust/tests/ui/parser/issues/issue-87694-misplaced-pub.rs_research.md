# Research: sources/rust/tests/ui/parser/issues/issue-87694-misplaced-pub.rs

## Purpose

`sources/rust/tests/ui/parser/issues/issue-87694-misplaced-pub.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `issue-87694-misplaced-pub.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `unsafe`, and `parser recovery`; inline expected diagnostics for ERROR, NOTE, HELP, SUGGESTION.

## Important APIs/Data Structures

Named Rust items include functions: `test`.

Semantic focus terms are `test`, `unsafe`, and `parser recovery`.

## Control Flow

rustc parses and type-checks the top-level item set, with helper functions such as `test` supplying the interesting bodies. Expected diagnostics anchor the flow at annotated spans, including `expected one of `async`, `extern`, `fn`, `safe`, or `unsafe`, found keyword `pub``, `expected one of `async`, `extern`, `fn`, `safe`, or `unsafe``, and `visibility `pub` must come before `const``. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

No compiletest header directives are present, so the file relies on default UI-test behavior and inline diagnostic annotations if any. Useful signals: compiletest should classify this as a compile-fail diagnostic test; 4 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
