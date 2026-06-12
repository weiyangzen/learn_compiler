# Research: sources/rust/tests/ui/parser/triple-colon-delegation.rs

## Purpose
This UI parser test targets the syntax scenario named `triple-colon-delegation.rs` and keeps rustc parse or recovery behavior stable. In the broader `parser` UI-test area, it exercises parser and lexer behavior for deliberately narrow syntax cases.

## Important APIs/Data Structures
- Named Rust items in this source: trait `Trait`, fn `foo`, struct `F`, impl `Trait`, mod `to_reuse`, fn `bar`, mod `fn_to_other`, struct `S`, mod `to_import`, fn `check`.
- Feature-gated surface area: `fn_delegation`.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.
- Trait, trait-object, or bound syntax is relevant to parser disambiguation and type checking.

## Control Flow
- rustc parses the crate, applies UI-test directives, and either reaches later compiler phases or emits annotated parse/lex diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Loop or conditional constructs exercise pattern grammar in control-flow heads as well as body parsing/recovery.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: trait `Trait`, fn `foo`, struct `F`, impl `Trait`, mod `to_reuse`, fn `bar`.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `fn_delegation`.
- Crate or item attributes observed include: `allow(incomplete_features, unused)`.

## Integration Points
- Integrates with rustc lexer/parser recovery, AST lowering entry points for item/type/pattern/expression grammar, and UI stderr normalization.

## Risks
- Parser recovery, token splitting, delimiter matching, and diagnostic span changes can alter the expected UI output.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.

## Test/Build Signals
- Visible UI directives: //@ run-rustfix.
- Inline diagnostic annotations present: ERROR=3.
- Representative annotated diagnostics: ERROR `path separator must be a double colon`; ERROR `path separator must be a double colon`; ERROR `path separator must be a double colon`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
