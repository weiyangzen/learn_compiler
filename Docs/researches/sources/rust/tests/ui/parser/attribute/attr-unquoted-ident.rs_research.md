# Research: sources/rust/tests/ui/parser/attribute/attr-unquoted-ident.rs

## Purpose

`sources/rust/tests/ui/parser/attribute/attr-unquoted-ident.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `attr-unquoted-ident.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `compile-flags`, `cfg(`, `allow(`, `macro_rules!`, and `parser recovery`; inline expected diagnostics for ERROR, HELP, NOTE; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `main`; structs: `S`; macros: `make`.

Important attributes are `allow(unexpected_cfgs)`, `cfg(key=foo)`, `cfg(key="bar")`, `cfg(key=foo bar baz)`, `cfg(key=foo 1 bar 2.0 baz.)`, and `doc(alias = $name)`.

Semantic focus terms are `compile-flags`, `cfg(`, `allow(`, `macro_rules!`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Macro expansion is part of the flow through `make`, so parser and diagnostic behavior depends on both the invocation tokens and the expanded fragments. Expected diagnostics anchor the flow at annotated spans, including `expected a literal (`1u8`, `1.0f32`, `"string"`, etc.) here, found`, `surround the identifier with quotation marks to make it into a string literal`, and `expressions are not allowed here`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on harness configuration `compile-flags: -Zdeduplicate-diagnostics=yes`; the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

Compiletest directives include `compile-flags: -Zdeduplicate-diagnostics=yes`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 14 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
