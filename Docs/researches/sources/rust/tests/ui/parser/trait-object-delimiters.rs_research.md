# Research: sources/rust/tests/ui/parser/trait-object-delimiters.rs

## Purpose
This UI parser test targets the syntax scenario named `trait-object-delimiters.rs` and keeps rustc parse or recovery behavior stable. In the broader `parser` UI-test area, it exercises parser and lexer behavior for deliberately narrow syntax cases.

## Important APIs/Data Structures
- Named Rust items in this source: fn `foo1`, fn `foo2`, fn `foo2_no_space`, fn `foo3`, fn `foo4`, fn `foo5`, fn `main`.
- Important tested constructs: trait-object syntax.
- Trait, trait-object, or bound syntax is relevant to parser disambiguation and type checking.

## Control Flow
- rustc parses the crate, applies UI-test directives, and either reaches later compiler phases or emits annotated parse/lex diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `foo1`, fn `foo2`, fn `foo2_no_space`, fn `foo3`, fn `foo4`, fn `foo5`.
- Focused constructs in the file include trait-object syntax.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.

## Integration Points
- Integrates with rustc lexer/parser recovery, AST lowering entry points for item/type/pattern/expression grammar, and UI stderr normalization.
- Edition directives or edition-sensitive syntax connect this test to migration and compatibility behavior.

## Risks
- Parser recovery, token splitting, delimiter matching, and diagnostic span changes can alter the expected UI output.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- Visible UI directives: //@ edition:2018.
- Inline diagnostic annotations present: ERROR=10.
- Representative annotated diagnostics: ERROR `ambiguous `+` in a type`; ERROR `only auto traits can be used as additional traits in a trait object`; ERROR `incorrect parentheses around trait bounds`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
