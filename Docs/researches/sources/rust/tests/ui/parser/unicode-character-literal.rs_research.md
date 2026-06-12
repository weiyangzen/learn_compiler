# Research: sources/rust/tests/ui/parser/unicode-character-literal.rs

## Purpose
Primary source comment: Regression test for #88684: Improve diagnostics for combining marks. In the broader `parser` UI-test area, this test exercises parser and lexer behavior for deliberately narrow syntax cases.
Additional source comments highlight: in character literals.

## Important APIs/Data Structures
- Named Rust items in this source: fn `main`.
- Important tested constructs: Unicode or encoding handling.

## Control Flow
- rustc parses the crate, applies UI-test directives, and either reaches later compiler phases or emits annotated parse/lex diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `main`.
- Focused constructs in the file include Unicode or encoding handling.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.

## Integration Points
- Integrates with rustc lexer/parser recovery, AST lowering entry points for item/type/pattern/expression grammar, and UI stderr normalization.

## Risks
- Parser recovery, token splitting, delimiter matching, and diagnostic span changes can alter the expected UI output.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Unicode and encoding cases are sensitive to byte offsets, normalization, lexer classification, and diagnostic rendering.

## Test/Build Signals
- Visible UI directives: //@ run-rustfix.
- Inline diagnostic annotations present: ERROR=3, HELP=3, NOTE=3.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
