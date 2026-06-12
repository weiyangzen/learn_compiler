# Research: sources/rust/tests/ui/parser/expr-as-stmt.rs

## Purpose

`sources/rust/tests/ui/parser/expr-as-stmt.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `expr-as-stmt.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `allow(`, `unsafe`, and `parser recovery`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `foo`, `bar`, `zul`, `baz`, `moo`, `qux`, `space_cadet`, `revenge_from_mars`, `attack_from_mars`, and `asteroids`.

Important attributes are `allow(unused_variables)`, `allow(dead_code)`, and `allow(unused_must_use)`.

Semantic focus terms are `allow(`, `unsafe`, and `parser recovery`.

## Control Flow

rustc parses and type-checks the top-level item set, with helper functions such as `foo`, `bar`, `zul`, `baz`, `moo`, and `qux` supplying the interesting bodies. Expected diagnostics anchor the flow at annotated spans, including `expected expression, found `+``, `mismatched types`, and `leading `+` is not supported`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on harness configuration `rustfix-only-machine-applicable`; the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics; target filters in compiletest directives must stay aligned with platform support.

## Test/Build Signals

Compiletest directives include `run-rustfix`; `rustfix-only-machine-applicable`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 28 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
