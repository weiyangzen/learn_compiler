# Research: sources/rust/tests/ui/parser/async-with-nonterminal-block.rs

## Purpose

`sources/rust/tests/ui/parser/async-with-nonterminal-block.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a check-pass type/parser test, `async-with-nonterminal-block.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `check-pass`, `edition`, `macro_rules!`, and `parser recovery`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `other`, and `main`; macros: `create_async`.

Semantic focus terms are `check-pass`, `edition`, `macro_rules!`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Macro expansion is part of the flow through `create_async`, so parser and diagnostic behavior depends on both the invocation tokens and the expanded fragments. The resulting compiletest mode is a check-pass type/parser test.

## Dependencies

This test depends on harness configuration `edition:2021`; the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

Compiletest directives include `check-pass`; `edition:2021`. Useful signals: compiletest should classify this as a check-pass type/parser test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; the relevant `.stderr` normalization should remain stable for parser wording and spans.
