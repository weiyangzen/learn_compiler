# Research: sources/rust/tests/ui/parser/issues/auxiliary/issue-94340-inc.rs

## Purpose

`sources/rust/tests/ui/parser/issues/auxiliary/issue-94340-inc.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a default UI compile test, `issue-94340-inc.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `deny(`, and `parser recovery`.

## Important APIs/Data Structures

The file is primarily a syntax or diagnostic fixture with few durable named APIs; its important surface is the exact token stream presented to rustc.

Important attributes are `deny(rust_2018_idioms)`, and `deny(unused_must_use)`.

Semantic focus terms are `deny(`, and `parser recovery`.

## Control Flow

The control flow is mostly compile-time: rustc parses the fixture, expands any macros, applies attributes, and either accepts the source or emits the expected diagnostics. The resulting compiletest mode is a default UI compile test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

No compiletest header directives are present, so the file relies on default UI-test behavior and inline diagnostic annotations if any. Useful signals: compiletest should classify this as a default UI compile test; the relevant `.stderr` normalization should remain stable for parser wording and spans.
