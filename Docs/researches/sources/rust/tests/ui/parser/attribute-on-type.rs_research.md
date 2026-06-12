# Research: sources/rust/tests/ui/parser/attribute-on-type.rs

## Purpose

`sources/rust/tests/ui/parser/attribute-on-type.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `attribute-on-type.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `cfg(`, `allow(`, `Box`, `Vec`, and `parser recovery`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `main`, and `g`; structs: `Foo`, `Bar`, `Baz`, and `S`; statics: `str`; consts: `N`.

Important attributes are `allow(dead_code, unused_variables)`, `cfg(not(wrong))`, `attr`, `cfg(false)`, `derive(Debug)`, and `cfg(feature = "test")`.

Semantic focus terms are `test`, `cfg(`, `allow(`, `Box`, `Vec`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `attributes cannot be applied to generic arguments`, and `attributes cannot be applied to types`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

Compiletest directives include `Regression test for: <https://github.com/rust-lang/rust/issues/144132>`; `<https://github.com/rust-lang/rust/issues/135017>`; `run-rustfix`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 15 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
