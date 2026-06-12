# Research: sources/rust/tests/ui/parser/issues/issue-65257-invalid-var-decl-recovery.rs

## Purpose

`sources/rust/tests/ui/parser/issues/issue-65257-invalid-var-decl-recovery.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `issue-65257-invalid-var-decl-recovery.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `parser recovery`; inline expected diagnostics for ERROR, HELP.

## Important APIs/Data Structures

Named Rust items include functions: `main`.

Semantic focus terms are `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `invalid variable declaration`, `write `let` instead of `auto` to introduce a new variable`, and `write `let` instead of `var` to introduce a new variable`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

No compiletest header directives are present, so the file relies on default UI-test behavior and inline diagnostic annotations if any. Useful signals: compiletest should classify this as a compile-fail diagnostic test; 13 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
