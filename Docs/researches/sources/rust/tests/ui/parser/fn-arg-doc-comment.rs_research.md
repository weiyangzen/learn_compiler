# Research: sources/rust/tests/ui/parser/fn-arg-doc-comment.rs

## Purpose

`sources/rust/tests/ui/parser/fn-arg-doc-comment.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `fn-arg-doc-comment.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `allow(`, `parser`, and `parser recovery`; inline expected diagnostics for NOTE, ERROR.

## Important APIs/Data Structures

Named Rust items include functions: `f`, `bar`, and `main`.

Important attributes are `allow(dead_code)`.

Semantic focus terms are `allow(`, `parser`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `function defined here`, `documentation comments cannot be applied to function parameters`, and `doc comments are not allowed here`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

No compiletest header directives are present, so the file relies on default UI-test behavior and inline diagnostic annotations if any. Useful signals: compiletest should classify this as a compile-fail diagnostic test; 14 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
