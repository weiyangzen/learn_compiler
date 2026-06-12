# Research: sources/rust/tests/ui/parser/default-on-wrong-item-kind.rs

## Purpose

`sources/rust/tests/ui/parser/default-on-wrong-item-kind.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `default-on-wrong-item-kind.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `cfg(`, `union`, `macro_rules!`, `extern "C"`, and `parser recovery`; inline expected diagnostics for ERROR.

## Important APIs/Data Structures

Named Rust items include functions: `main`, and `foo`; structs: `foo`, `cannot`, and `is`; enums: `foo`, `cannot`, and `is`; unions: `foo`, `cannot`, and `is`; traits: `foo`, `cannot`, `alias`, `is`, and `T`; macros: `foo`; mods: `free_items`, and `foo`; statics: `foo`, and `item`; consts: `foo`.

Important attributes are `cfg(false)`.

Semantic focus terms are `test`, `cfg(`, `union`, `macro_rules!`, `extern "C"`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Macro expansion is part of the flow through `foo`, so parser and diagnostic behavior depends on both the invocation tokens and the expanded fragments. Expected diagnostics anchor the flow at annotated spans, including `an extern crate cannot be `default``, `a `use` import cannot be `default``, and `a static item cannot be `default``. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

No compiletest header directives are present, so the file relies on default UI-test behavior and inline diagnostic annotations if any. Useful signals: compiletest should classify this as a compile-fail diagnostic test; 99 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
