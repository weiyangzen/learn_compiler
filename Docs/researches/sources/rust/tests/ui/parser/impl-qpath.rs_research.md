# Research: sources/rust/tests/ui/parser/impl-qpath.rs

## Purpose

`sources/rust/tests/ui/parser/impl-qpath.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a check-pass type/parser test, `impl-qpath.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `compile-flags`, `check-pass`, and `parser recovery`; compiletest metadata.

## Important APIs/Data Structures

The file is primarily a syntax or diagnostic fixture with few durable named APIs; its important surface is the exact token stream presented to rustc.

Semantic focus terms are `compile-flags`, `check-pass`, and `parser recovery`.

## Control Flow

The control flow is mostly compile-time: rustc parses the fixture, expands any macros, applies attributes, and either accepts the source or emits the expected diagnostics. The resulting compiletest mode is a check-pass type/parser test.

## Dependencies

This test depends on harness configuration `compile-flags: -Z parse-crate-root-only`; the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

Compiletest directives include `check-pass`; `compile-flags: -Z parse-crate-root-only`. Useful signals: compiletest should classify this as a check-pass type/parser test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; the relevant `.stderr` normalization should remain stable for parser wording and spans.
