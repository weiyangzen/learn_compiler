# Research: sources/rust/tests/ui/parser/const-recover-semi-issue-151149.rs

## Purpose

`sources/rust/tests/ui/parser/const-recover-semi-issue-151149.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `const-recover-semi-issue-151149.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `feature(`, `allow(`, and `parser recovery`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `const_default`, `val`, `foo`, `bar`, `baz`, and `main`; traits: `ConstDefault`; statics: `u8`; consts: `C`.

Important attributes are `feature(const_trait_impl)`, `allow(dead_code)`, and `allow(unused)`.

Semantic focus terms are `feature(`, `allow(`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `expected `;`, found keyword `const``, `expected `;``, and `expected `;`, found `}``. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics; unstable feature gates may be renamed, stabilized, or removed.

## Test/Build Signals

Compiletest directives include `run-rustfix`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 4 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
