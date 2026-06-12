# Research: sources/rust/tests/ui/parser/trait-object-lifetime-parens.rs

## Purpose
Primary source comment: [e2021]~^ ERROR expected a type, found a trait. In the broader `parser` UI-test area, this test exercises parser and lexer behavior for deliberately narrow syntax cases.
Additional source comments highlight: FIXME: It'd be great if we could suggest removing the parentheses here too.; [e2015]~v ERROR lifetimes must be followed by `+` to form a trait object type.

## Important APIs/Data Structures
- Named Rust items in this source: trait `Trait`, fn `f`, fn `check`, fn `main`.
- Important tested constructs: trait-object syntax.
- Trait, trait-object, or bound syntax is relevant to parser disambiguation and type checking.

## Control Flow
- rustc parses the crate, applies UI-test directives, and either reaches later compiler phases or emits annotated parse/lex diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: trait `Trait`, fn `f`, fn `check`, fn `main`.
- Focused constructs in the file include trait-object syntax.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Crate or item attributes observed include: `cfg_attr(e2015, allow(bare_trait_objects))`.

## Integration Points
- Integrates with rustc lexer/parser recovery, AST lowering entry points for item/type/pattern/expression grammar, and UI stderr normalization.
- Edition directives or edition-sensitive syntax connect this test to migration and compatibility behavior.
- Revision annotations allow the same source to validate multiple compiler configurations or feature states.

## Risks
- Parser recovery, token splitting, delimiter matching, and diagnostic span changes can alter the expected UI output.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- Visible UI directives: //@ revisions: e2015 e2021; //@[e2015] edition: 2015; //@[e2021] edition: 2021.
- Inline diagnostic annotations present: ERROR=2.
- Representative annotated diagnostics: ERROR `lifetime bounds may not be parenthesized`; ERROR `lifetime bounds may not be parenthesized`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
