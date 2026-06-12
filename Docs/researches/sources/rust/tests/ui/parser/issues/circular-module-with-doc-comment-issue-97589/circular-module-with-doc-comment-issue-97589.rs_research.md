# Research: sources/rust/tests/ui/parser/issues/circular-module-with-doc-comment-issue-97589/circular-module-with-doc-comment-issue-97589.rs

## Purpose

`sources/rust/tests/ui/parser/issues/circular-module-with-doc-comment-issue-97589/circular-module-with-doc-comment-issue-97589.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `circular-module-with-doc-comment-issue-97589.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, and `parser recovery`; inline expected diagnostics for ERROR.

## Important APIs/Data Structures

Named Rust items include mods: `recursive`.

Important attributes are `crate_type = "lib"`.

Semantic focus terms are `test`, and `parser recovery`.

## Control Flow

The control flow is mostly compile-time: rustc parses the fixture, expands any macros, applies attributes, and either accepts the source or emits the expected diagnostics. Expected diagnostics anchor the flow at annotated spans, including `circular modules: $DIR/recursive.rs -> $DIR/recursive.rs`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

No compiletest header directives are present, so the file relies on default UI-test behavior and inline diagnostic annotations if any. Useful signals: compiletest should classify this as a compile-fail diagnostic test; 1 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
