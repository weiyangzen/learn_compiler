# Research: sources/rust/tests/ui/parser/unsafe-mod.rs

## Purpose
This UI parser test targets the syntax scenario named `unsafe-mod.rs` and keeps rustc parse or recovery behavior stable. In the broader `parser` UI-test area, it exercises parser and lexer behavior for deliberately narrow syntax cases.

## Important APIs/Data Structures
- Named Rust items in this source: mod `m`, mod `n`, fn `main`.
- Important tested constructs: foreign/unsafe syntax.

## Control Flow
- rustc parses the crate, applies UI-test directives, and either reaches later compiler phases or emits annotated parse/lex diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: mod `m`, mod `n`, fn `main`.
- Focused constructs in the file include foreign/unsafe syntax.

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
- Representative annotated diagnostics: ERROR `module cannot be declared unsafe`; ERROR `module cannot be declared unsafe`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
