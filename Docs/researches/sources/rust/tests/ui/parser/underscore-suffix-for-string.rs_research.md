# Research: sources/rust/tests/ui/parser/underscore-suffix-for-string.rs

## Purpose
Primary source comment: This is ok, because `__` is a valid identifier and the macro consumes it. In the broader `parser` UI-test area, this test exercises parser and lexer behavior for deliberately narrow syntax cases.
Additional source comments highlight: before proper parsing happens.

## Important APIs/Data Structures
- Named Rust items in this source: macro_rules! `sink`, fn `main`.
- Important tested constructs: macro expansion interaction.

## Control Flow
- rustc parses the crate, applies UI-test directives, and either reaches later compiler phases or emits annotated parse/lex diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Macro invocations or definitions add an expansion boundary where parser and diagnostic behavior must remain stable.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: macro_rules! `sink`, fn `main`.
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
- Inline diagnostic annotations present: ERROR=2.
- Representative annotated diagnostics: ERROR `underscore literal suffix is not allowed`; ERROR `underscore literal suffix is not allowed`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
