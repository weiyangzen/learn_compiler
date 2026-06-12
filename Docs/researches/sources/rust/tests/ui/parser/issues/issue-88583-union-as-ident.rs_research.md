# Research: sources/rust/tests/ui/parser/issues/issue-88583-union-as-ident.rs

## Purpose

`sources/rust/tests/ui/parser/issues/issue-88583-union-as-ident.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a check-pass type/parser test, `issue-88583-union-as-ident.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `check-pass`, `allow(`, `union`, and `parser recovery`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `new`, and `main`; structs: `union`.

Important attributes are `allow(non_camel_case_types)`.

Semantic focus terms are `check-pass`, `allow(`, `union`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. The resulting compiletest mode is a check-pass type/parser test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

Compiletest directives include `check-pass`. Useful signals: compiletest should classify this as a check-pass type/parser test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; the relevant `.stderr` normalization should remain stable for parser wording and spans.
