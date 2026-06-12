# Research: sources/rust/tests/ui/parser/bad-let-else-statement.rs

## Purpose

`sources/rust/tests/ui/parser/bad-let-else-statement.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `bad-let-else-statement.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `feature(`, `allow(`, `Result`, `macro_rules!`, and `parser recovery`; inline expected diagnostics for ERROR, WARN.

## Important APIs/Data Structures

Named Rust items include functions: `a`, `b`, `c`, `d`, `e`, `f`, `g`, `h`, `i`, and `j`; structs: `X`; macros: `a`, `b`, and `primitive`; statics: `dyn`; consts: `RANGE`.

Important attributes are `feature(yeet_expr)`, `allow(incomplete_features)`, and `feature(explicit_tail_calls)`.

Semantic focus terms are `feature(`, `allow(`, `Result`, `macro_rules!`, and `parser recovery`.

## Control Flow

rustc parses and type-checks the top-level item set, with helper functions such as `a`, `b`, `c`, `d`, `e`, and `f` supplying the interesting bodies. Macro expansion is part of the flow through `a`, `b`, and `primitive`, so parser and diagnostic behavior depends on both the invocation tokens and the expanded fragments. Expected diagnostics anchor the flow at annotated spans, including `right curly brace `}` before `else` in a `let...else` statement not allowed`, ``for...else` loops are not supported`, and `loop...else` loops are not supported`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics; unstable feature gates may be renamed, stabilized, or removed.

## Test/Build Signals

No compiletest header directives are present, so the file relies on default UI-test behavior and inline diagnostic annotations if any. Useful signals: compiletest should classify this as a compile-fail diagnostic test; 24 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
