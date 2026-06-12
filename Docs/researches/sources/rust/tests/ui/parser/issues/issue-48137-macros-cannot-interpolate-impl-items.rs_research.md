# Research: sources/rust/tests/ui/parser/issues/issue-48137-macros-cannot-interpolate-impl-items.rs

## Purpose

`sources/rust/tests/ui/parser/issues/issue-48137-macros-cannot-interpolate-impl-items.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a check-pass type/parser test, `issue-48137-macros-cannot-interpolate-impl-items.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `check-pass`, `macro_rules!`, `extern "C"`, and `parser recovery`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `main`, and `foo`; structs: `S`; traits: `T`; macros: `mac_impl`, `mac_trait`, and `mac_extern`.

Semantic focus terms are `check-pass`, `macro_rules!`, `extern "C"`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Macro expansion is part of the flow through `mac_impl`, `mac_trait`, and `mac_extern`, so parser and diagnostic behavior depends on both the invocation tokens and the expanded fragments. The resulting compiletest mode is a check-pass type/parser test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

Compiletest directives include `check-pass`. Useful signals: compiletest should classify this as a check-pass type/parser test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; the relevant `.stderr` normalization should remain stable for parser wording and spans.
