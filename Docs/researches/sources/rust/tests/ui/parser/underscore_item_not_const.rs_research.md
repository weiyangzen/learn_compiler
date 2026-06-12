# Research: sources/rust/tests/ui/parser/underscore_item_not_const.rs

## Purpose
Primary source comment: Test that various non-const items do not syntactically permit `_` as a name. In the broader `parser` UI-test area, this test exercises parser and lexer behavior for deliberately narrow syntax cases.

## Important APIs/Data Structures
- Named Rust items in this source: static `_`, struct `_`, enum `_`, fn `_`, mod `_`, type `_`, trait `_`, macro_rules! `_`, fn `main`.
- Important tested constructs: macro expansion interaction.
- Enums or variants provide constructors used by pattern matching, exhaustiveness, and constructor/field-count diagnostics.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.
- Trait, trait-object, or bound syntax is relevant to parser disambiguation and type checking.

## Control Flow
- rustc parses the crate, applies UI-test directives, and either reaches later compiler phases or emits annotated parse/lex diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- Macro invocations or definitions add an expansion boundary where parser and diagnostic behavior must remain stable.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: static `_`, struct `_`, enum `_`, fn `_`, mod `_`, type `_`.
- Focused constructs in the file include macro expansion interaction.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.

## Integration Points
- Integrates with rustc lexer/parser recovery, AST lowering entry points for item/type/pattern/expression grammar, and UI stderr normalization.

## Risks
- Parser recovery, token splitting, delimiter matching, and diagnostic span changes can alter the expected UI output.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=12.
- Representative annotated diagnostics: ERROR `expected identifier, found reserved identifier `_``; ERROR `expected identifier, found reserved identifier `_``; ERROR `expected identifier, found reserved identifier `_``.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
