# Research: sources/rust/tests/ui/parser/issues/issue-48137-macros-cannot-interpolate-impl-items-bad-variants.rs

## Purpose

`sources/rust/tests/ui/parser/issues/issue-48137-macros-cannot-interpolate-impl-items-bad-variants.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `issue-48137-macros-cannot-interpolate-impl-items-bad-variants.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `macro_rules!`, `extern "C"`, and `parser recovery`; inline expected diagnostics for ERROR.

## Important APIs/Data Structures

Named Rust items include functions: `main`; structs: `S`, `BadS`, and `is`; enums: `BadE`, and `is`; traits: `T`; macros: `expand_to_enum`, `mac_impl`, `mac_trait`, and `mac_extern`.

Semantic focus terms are `macro_rules!`, `extern "C"`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Macro expansion is part of the flow through `expand_to_enum`, `mac_impl`, `mac_trait`, and `mac_extern`, so parser and diagnostic behavior depends on both the invocation tokens and the expanded fragments. Expected diagnostics anchor the flow at annotated spans, including `enum is not supported in `trait`s or `impl`s`, `enum is not supported in `extern` blocks`, and `struct is not supported in `trait`s or `impl`s`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

No compiletest header directives are present, so the file relies on default UI-test behavior and inline diagnostic annotations if any. Useful signals: compiletest should classify this as a compile-fail diagnostic test; 6 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
