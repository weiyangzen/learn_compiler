# Research: sources/rust/tests/ui/parser/assoc/assoc-static-semantic-fail.rs

## Purpose

`sources/rust/tests/ui/parser/assoc/assoc-static-semantic-fail.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `assoc-static-semantic-fail.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `feature(`, and `parser recovery`; inline expected diagnostics for ERROR.

## Important APIs/Data Structures

Named Rust items include functions: `main`; structs: `S`; traits: `T`; statics: `X`, `IA`, `IB`, `IC`, `item`, `ID`, `TA`, `TB`, `TC`, and `TD`.

Important attributes are `feature(specialization)`.

Semantic focus terms are `feature(`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `associated `static` items are not allowed`, `associated constant in `impl` without body`, and `a static item cannot be `default``. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics; unstable feature gates may be renamed, stabilized, or removed.

## Test/Build Signals

No compiletest header directives are present, so the file relies on default UI-test behavior and inline diagnostic annotations if any. Useful signals: compiletest should classify this as a compile-fail diagnostic test; 24 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
