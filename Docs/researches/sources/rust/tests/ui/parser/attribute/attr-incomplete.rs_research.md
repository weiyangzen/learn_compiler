# Research: sources/rust/tests/ui/parser/attribute/attr-incomplete.rs

## Purpose

`sources/rust/tests/ui/parser/attribute/attr-incomplete.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a compile-fail diagnostic test, `attr-incomplete.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `cfg(`, and `parser recovery`; inline expected diagnostics for ERROR.

## Important APIs/Data Structures

Named Rust items include functions: `test1`, `test2`, `test3`, `test4`, and `main`.

Important attributes are `cfg(target-os = "windows")`, `cfg(target_os = %)`, `cfg(target_os?)`, and `cfg[target_os`.

Semantic focus terms are `test`, `cfg(`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `expected one of `(`, `,`, `::`, or `=`, found `-``, `expected a literal (`1u8`, `1.0f32`, `"string"`, etc.) here, found `%``, and `expected one of `(`, `,`, `::`, or `=`, found `?``. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

No compiletest header directives are present, so the file relies on default UI-test behavior and inline diagnostic annotations if any. Useful signals: compiletest should classify this as a compile-fail diagnostic test; 4 inline diagnostic annotation(s) should continue to match rustc output; the relevant `.stderr` normalization should remain stable for parser wording and spans.
