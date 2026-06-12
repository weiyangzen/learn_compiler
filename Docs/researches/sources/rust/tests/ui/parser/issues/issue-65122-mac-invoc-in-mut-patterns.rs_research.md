# Research: sources/rust/tests/ui/parser/issues/issue-65122-mac-invoc-in-mut-patterns.rs

## Purpose

`sources/rust/tests/ui/parser/issues/issue-65122-mac-invoc-in-mut-patterns.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `issue-65122-mac-invoc-in-mut-patterns.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `parser`, `macro_rules!`, and `parser recovery`; inline expected diagnostics for ERROR.

## Important APIs/Data Structures

Named Rust items include functions: `make_all_value_bindings_mutable`, `foo`, and `main`; macros: `mac1`, and `mac2`.

Semantic focus terms are `test`, `parser`, `macro_rules!`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Macro expansion is part of the flow through `mac1`, and `mac2`, so parser and diagnostic behavior depends on both the invocation tokens and the expanded fragments. Expected diagnostics anchor the flow at annotated spans, including ``mut` must be followed by a named binding`, `expected identifier, found metavariable`, and `cannot find macro `does_not_exist` in this scope`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

No compiletest header directives are present, so the file relies on default UI-test behavior and inline diagnostic annotations if any. Useful signals: compiletest should classify this as a compile-fail diagnostic test; 5 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
