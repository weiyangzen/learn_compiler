# Research: sources/rust/tests/ui/parser/doc-comment-in-generic.rs

## Purpose

`sources/rust/tests/ui/parser/doc-comment-in-generic.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a check-pass type/parser test, `doc-comment-in-generic.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `check-pass`, and `parser recovery`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include traits: `Layer`.

Important attributes are `crate_type = "lib"`.

Semantic focus terms are `test`, `check-pass`, and `parser recovery`.

## Control Flow

The control flow is mostly compile-time: rustc parses the fixture, expands any macros, applies attributes, and either accepts the source or emits the expected diagnostics. The resulting compiletest mode is a check-pass type/parser test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

Compiletest directives include `Tests correct parsing of doc comments on generic parameters in traits.`; `Checks that compiler doesn't panic when processing this.`; `check-pass`. Useful signals: compiletest should classify this as a check-pass type/parser test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; the relevant `.stderr` normalization should remain stable for parser wording and spans.
