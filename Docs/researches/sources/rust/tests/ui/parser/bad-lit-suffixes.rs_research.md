# Research: sources/rust/tests/ui/parser/bad-lit-suffixes.rs

## Purpose

`sources/rust/tests/ui/parser/bad-lit-suffixes.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `bad-lit-suffixes.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `feature(`, `extern "C"`, and `parser recovery`; inline expected diagnostics for WARN, ERROR.

## Important APIs/Data Structures

Named Rust items include functions: `foo`, `main`, `f`, `g`, and `woof`; structs: `S`.

Important attributes are `feature(rustc_attrs)`, `rustc_dummy = "string"suffix`, `must_use = "string"suffix`, `link(name = "string"suffix)`, and `rustc_confusables("blah"suffix)`.

Semantic focus terms are `feature(`, `extern "C"`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `missing_abi`, `suffixes on string literals are invalid`, and `suffixes on byte string literals are invalid`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics; unstable feature gates may be renamed, stabilized, or removed.

## Test/Build Signals

No compiletest header directives are present, so the file relies on default UI-test behavior and inline diagnostic annotations if any. Useful signals: compiletest should classify this as a compile-fail diagnostic test; 23 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
