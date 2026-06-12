# Research: sources/rust/tests/ui/parser/ufcs-return-unused-parens.rs

## Purpose
Primary source comment: Check that UFCS syntax works correctly in return statements. In the broader `parser` UI-test area, this test exercises parser and lexer behavior for deliberately narrow syntax cases.
Additional source comments highlight: without requiring workaround parentheses.; Regression test for <https://github.com/rust-lang/rust/issues/37765>.

## Important APIs/Data Structures
- Named Rust items in this source: fn `with_parens`, fn `no_parens`, fn `main`.

## Control Flow
- rustc parses the crate, applies UI-test directives, and either reaches later compiler phases or emits annotated parse/lex diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `with_parens`, fn `no_parens`, fn `main`.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Crate or item attributes observed include: `allow(dead_code)`, `warn(unused_parens)`.

## Integration Points
- Integrates with rustc lexer/parser recovery, AST lowering entry points for item/type/pattern/expression grammar, and UI stderr normalization.
- Runtime integration matters because the test is expected to execute, not only type-check.

## Risks
- Parser recovery, token splitting, delimiter matching, and diagnostic span changes can alter the expected UI output.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- Visible UI directives: //@ run-pass; //@ run-rustfix.
- Inline diagnostic annotations present: WARN=1.
- Representative annotated diagnostics: WARN `unnecessary parentheses around `return` value`.
- The `run-pass` signal means the compiled program is expected to build and execute successfully.
