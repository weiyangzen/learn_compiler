# Research: sources/rust/tests/ui/parser/doc-comment-after-missing-comma-issue-142311.rs

## Purpose

`sources/rust/tests/ui/parser/doc-comment-after-missing-comma-issue-142311.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `doc-comment-after-missing-comma-issue-142311.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `parser`, and `parser recovery`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `foo`, `bar`, and `main`; enums: `Foo`.

Semantic focus terms are `parser`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `expected one of `(`, `,`, `=`, `{`, or `}`, found doc comment `/// Like where people drink``, `expected one of `(`, `,`, `=`, `{`, or `}`, found doc comment `///xxxxxx``, and `expected one of `,`, `.`, `;`, `?`, `]`, or an operator, found doc comment `///xxxxxx``. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

Compiletest directives include `Check that if the parser suggests converting `///` to a regular comment`; `when it appears after a missing comma in an list (e.g. `enum` variants).`; `Related issue`; `- https://github.com/rust-lang/rust/issues/142311`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 5 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
