# Research: sources/rust/tests/ui/parser/where_with_bound.rs

## Purpose
This UI parser test targets the syntax scenario named `where_with_bound.rs` and keeps rustc parse or recovery behavior stable. In the broader `parser` UI-test area, it exercises parser and lexer behavior for deliberately narrow syntax cases.

## Important APIs/Data Structures
- Named Rust items in this source: fn `foo`, fn `main`.

## Control Flow
- rustc parses the crate, applies UI-test directives, and either reaches later compiler phases or emits annotated parse/lex diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `foo`, fn `main`.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.

## Integration Points
- Integrates with rustc lexer/parser recovery, AST lowering entry points for item/type/pattern/expression grammar, and UI stderr normalization.
- Edition directives or edition-sensitive syntax connect this test to migration and compatibility behavior.

## Risks
- Parser recovery, token splitting, delimiter matching, and diagnostic span changes can alter the expected UI output.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- Visible UI directives: //@ edition:2015.
- Inline diagnostic annotations present: ERROR=2.
- Representative annotated diagnostics: ERROR `generic parameters on `where` clauses are reserved for future use`; ERROR `cannot find type `Item` in the crate root`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
