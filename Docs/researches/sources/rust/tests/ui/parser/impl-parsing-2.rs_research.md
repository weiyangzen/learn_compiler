# Research: sources/rust/tests/ui/parser/impl-parsing-2.rs

## Purpose

`sources/rust/tests/ui/parser/impl-parsing-2.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `impl-parsing-2.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `unsafe`, and `parser recovery`; inline expected diagnostics for ERROR.

## Important APIs/Data Structures

The file is primarily a syntax or diagnostic fixture with few durable named APIs; its important surface is the exact token stream presented to rustc.

Semantic focus terms are `unsafe`, and `parser recovery`.

## Control Flow

The control flow is mostly compile-time: rustc parses the fixture, expands any macros, applies attributes, and either accepts the source or emits the expected diagnostics. Expected diagnostics anchor the flow at annotated spans, including `expected item, found keyword `unsafe``, and ``default` is not followed by an item`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

No compiletest header directives are present, so the file relies on default UI-test behavior and inline diagnostic annotations if any. Useful signals: compiletest should classify this as a compile-fail diagnostic test; 2 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
