# Research: sources/rust/tests/ui/parser/trait-bounds-not-on-impl.rs

## Purpose
This UI parser test targets the syntax scenario named `trait-bounds-not-on-impl.rs` and keeps rustc parse or recovery behavior stable. In the broader `parser` UI-test area, it exercises parser and lexer behavior for deliberately narrow syntax cases.

## Important APIs/Data Structures
- Named Rust items in this source: trait `Foo`, struct `Bar`, impl `Foo`, fn `main`.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.
- Trait, trait-object, or bound syntax is relevant to parser disambiguation and type checking.

## Control Flow
- rustc parses the crate, applies UI-test directives, and either reaches later compiler phases or emits annotated parse/lex diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- Loop or conditional constructs exercise pattern grammar in control-flow heads as well as body parsing/recovery.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: trait `Foo`, struct `Bar`, impl `Foo`, fn `main`.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.

## Integration Points
- Integrates with rustc lexer/parser recovery, AST lowering entry points for item/type/pattern/expression grammar, and UI stderr normalization.

## Risks
- Parser recovery, token splitting, delimiter matching, and diagnostic span changes can alter the expected UI output.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=1.
- Representative annotated diagnostics: ERROR `expected a trait, found type`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
