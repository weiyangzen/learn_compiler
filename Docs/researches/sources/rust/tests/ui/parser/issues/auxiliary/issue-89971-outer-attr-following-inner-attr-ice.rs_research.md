# Research: sources/rust/tests/ui/parser/issues/auxiliary/issue-89971-outer-attr-following-inner-attr-ice.rs

## Purpose

`sources/rust/tests/ui/parser/issues/auxiliary/issue-89971-outer-attr-following-inner-attr-ice.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a default UI compile test, `issue-89971-outer-attr-following-inner-attr-ice.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `allow(`, and `parser recovery`.

## Important APIs/Data Structures

Named Rust items include functions: `derive`; structs: `X`.

Important attributes are `proc_macro_derive(ICE)`, and `allow(missing_docs)`.

Imports include `proc_macro::TokenStream`.

External crate declarations include `proc_macro`.

Semantic focus terms are `allow(`, and `parser recovery`.

## Control Flow

rustc parses and type-checks the top-level item set, with helper functions such as `derive` supplying the interesting bodies. The resulting compiletest mode is a default UI compile test.

## Dependencies

This test depends on declared external crates `proc_macro`; standard or crate imports `proc_macro::TokenStream`; the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

No compiletest header directives are present, so the file relies on default UI-test behavior and inline diagnostic annotations if any. Useful signals: compiletest should classify this as a default UI compile test; the relevant `.stderr` normalization should remain stable for parser wording and spans.
