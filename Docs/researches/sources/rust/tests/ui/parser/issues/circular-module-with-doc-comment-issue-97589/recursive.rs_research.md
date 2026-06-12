# Research: sources/rust/tests/ui/parser/issues/circular-module-with-doc-comment-issue-97589/recursive.rs

## Purpose

`sources/rust/tests/ui/parser/issues/circular-module-with-doc-comment-issue-97589/recursive.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a default UI compile test, `recursive.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `parser recovery`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include mods: `recursive`.

Important attributes are `path = "recursive.rs"`.

Semantic focus terms are `parser recovery`.

## Control Flow

The control flow is mostly compile-time: rustc parses the fixture, expands any macros, applies attributes, and either accepts the source or emits the expected diagnostics. The resulting compiletest mode is a default UI compile test.

## Dependencies

This test depends on harness configuration `ignore-auxiliary (used by `./circular-module-with-doc-comment-issue-97589.rs`)`; the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are parser recovery changes can move errors between tokens or suppress later diagnostics; target filters in compiletest directives must stay aligned with platform support.

## Test/Build Signals

Compiletest directives include `ignore-auxiliary (used by `./circular-module-with-doc-comment-issue-97589.rs`)`; `this comment caused the circular dependency checker to break`. Useful signals: compiletest should classify this as a default UI compile test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; the relevant `.stderr` normalization should remain stable for parser wording and spans.
