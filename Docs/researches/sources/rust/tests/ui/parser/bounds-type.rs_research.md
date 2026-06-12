# Research: sources/rust/tests/ui/parser/bounds-type.rs

## Purpose

`sources/rust/tests/ui/parser/bounds-type.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `bounds-type.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `compile-flags`, `edition`, and `parser recovery`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `main`; structs: `S`; traits: `polarity`, `bounds`, and `not`.

Semantic focus terms are `compile-flags`, `edition`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including ``for<...>` binder not allowed with `?` trait polarity modifier`, ``?` may only modify trait bounds, not lifetime bounds`, and ``[const]` trait not allowed with `?` trait polarity modifier`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on harness configuration `compile-flags: -Z parse-crate-root-only`, and `edition: 2021`; the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

Compiletest directives include `compile-flags: -Z parse-crate-root-only`; `edition: 2021`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 9 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
