# Research: sources/rust/tests/ui/parser/issues/issue-89971-outer-attr-following-inner-attr-ice.rs

## Purpose

`sources/rust/tests/ui/parser/issues/issue-89971-outer-attr-following-inner-attr-ice.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `issue-89971-outer-attr-following-inner-attr-ice.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `deny(`, `proc-macro`, and `parser recovery`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `main`; structs: `Mew`.

Important attributes are `macro_use`, `deny(missing_docs)`, and `derive(ICE)`.

External crate declarations include `issue_89971_outer_attr_following_inner_attr_ice`.

Semantic focus terms are `deny(`, `proc-macro`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `an inner attribute is not permitted in this context`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on declared external crates `issue_89971_outer_attr_following_inner_attr_ice`; harness configuration `ignore-backends: gcc`; the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics; target filters in compiletest directives must stay aligned with platform support.

## Test/Build Signals

Compiletest directives include `proc-macro: issue-89971-outer-attr-following-inner-attr-ice.rs`; `ignore-backends: gcc`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 1 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
