# Research: sources/rust/tests/ui/parser/variadic-ffi-syntactic-pass.rs

## Purpose
This UI parser test targets the syntax scenario named `variadic-ffi-syntactic-pass.rs` and keeps rustc parse or recovery behavior stable. In the broader `parser` UI-test area, it exercises parser and lexer behavior for deliberately narrow syntax cases.

## Important APIs/Data Structures
- Named Rust items in this source: fn `main`, fn `f1_1`, fn `f1_2`, fn `f2_1`, fn `f2_2`, fn `f2_3`, fn `f3_1`, fn `f3_2`, fn `f3_3`, fn `e_f1`.
- Important tested constructs: range patterns, foreign/unsafe syntax, variadic FFI syntax.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.
- Trait, trait-object, or bound syntax is relevant to parser disambiguation and type checking.

## Control Flow
- rustc parses the crate, applies UI-test directives, and either reaches later compiler phases or emits annotated parse/lex diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `main`, fn `f1_1`, fn `f1_2`, fn `f2_1`, fn `f2_2`, fn `f2_3`.
- Focused constructs in the file include range patterns, foreign/unsafe syntax, variadic FFI syntax.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Crate or item attributes observed include: `cfg(false)`.

## Integration Points
- Integrates with rustc lexer/parser recovery, AST lowering entry points for item/type/pattern/expression grammar, and UI stderr normalization.

## Risks
- Parser recovery, token splitting, delimiter matching, and diagnostic span changes can alter the expected UI output.

## Test/Build Signals
- Visible UI directives: //@ check-pass.
- No inline `//~` diagnostics are visible; pass/fail intent comes from directives or compile outcome.
- The `check-pass` signal means analysis should succeed without requiring code generation.
