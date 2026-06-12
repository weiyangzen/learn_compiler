# Research: sources/rust/tests/ui/parser/issues/issue-35813-postfix-after-cast.rs

## Purpose

`sources/rust/tests/ui/parser/issues/issue-35813-postfix-after-cast.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `issue-35813-postfix-after-cast.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `edition`, `feature(`, `Pin`, `Box`, and `Vec`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `index_after_as_cast`, `index_after_cast_to_index`, `cast_after_cast`, `cast_cast_method_call`, `cast_cast_method_call_2`, `cast_cast_method_call_3`, `cast_cast_method_call_4`, `cast_cast_method_call_5`, `cast_cast_method_call_6`, and `cast_cast_method_call_7`; structs: `Foo`; statics: `bar`, and `bar2`.

Important attributes are `crate_type = "lib"`, `feature(type_ascription, const_index, const_trait_impl)`, and `derive(Default)`.

Imports include `std::future::Future`, and `std::pin::Pin`.

Semantic focus terms are `test`, `edition`, `feature(`, `Pin`, `Box`, `Vec`, `Result`, `parser`, and `parser recovery`.

## Control Flow

rustc parses and type-checks the top-level item set, with helper functions such as `index_after_as_cast`, `index_after_cast_to_index`, `cast_after_cast`, `cast_cast_method_call`, `cast_cast_method_call_2`, and `cast_cast_method_call_3` supplying the interesting bodies. Expected diagnostics anchor the flow at annotated spans, including `cast cannot be followed by indexing`, `expected one of`, and `expected `{`, found `:``. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on standard or crate imports `std::future::Future`, and `std::pin::Pin`; harness configuration `edition:2018`; the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics; unstable feature gates may be renamed, stabilized, or removed.

## Test/Build Signals

Compiletest directives include `edition:2018`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 39 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
