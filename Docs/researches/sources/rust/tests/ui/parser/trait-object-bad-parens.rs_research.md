# Research: sources/rust/tests/ui/parser/trait-object-bad-parens.rs

## Purpose
This UI parser test targets the syntax scenario named `trait-object-bad-parens.rs` and keeps rustc parse or recovery behavior stable. In the broader `parser` UI-test area, it exercises parser and lexer behavior for deliberately narrow syntax cases.

## Important APIs/Data Structures
- Named Rust items in this source: trait `Auto`, fn `main`.
- Important tested constructs: trait-object syntax.
- Feature-gated surface area: `auto_traits`, `negative_impls`.
- Trait, trait-object, or bound syntax is relevant to parser disambiguation and type checking.

## Control Flow
- rustc parses the crate, applies UI-test directives, and either reaches later compiler phases or emits annotated parse/lex diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: trait `Auto`, fn `main`.
- Focused constructs in the file include trait-object syntax.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `auto_traits`, `negative_impls`.
- Crate or item attributes observed include: `allow(bare_trait_objects)`.

## Integration Points
- Integrates with rustc lexer/parser recovery, AST lowering entry points for item/type/pattern/expression grammar, and UI stderr normalization.
- Edition directives or edition-sensitive syntax connect this test to migration and compatibility behavior.

## Risks
- Parser recovery, token splitting, delimiter matching, and diagnostic span changes can alter the expected UI output.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.

## Test/Build Signals
- Visible UI directives: //@ edition:2015..2021.
- Inline diagnostic annotations present: ERROR=4.
- Representative annotated diagnostics: ERROR `expected a path on the left-hand side of `+``; ERROR `expected a path on the left-hand side of `+``; ERROR `expected a path on the left-hand side of `+``.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
