# Research: sources/rust/tests/ui/parser/variadic-ffi-semantic-restrictions.rs

## Purpose
This UI parser test targets the syntax scenario named `variadic-ffi-semantic-restrictions.rs` and keeps rustc parse or recovery behavior stable. In the broader `parser` UI-test area, it exercises parser and lexer behavior for deliberately narrow syntax cases.

## Important APIs/Data Structures
- Named Rust items in this source: fn `main`, fn `f1_1`, fn `f1_2`, fn `f1_3`, fn `f2_1`, fn `f2_2`, fn `f2_3`, fn `f3_1`, fn `f3_2`, fn `f3_3`.
- Important tested constructs: range patterns, foreign/unsafe syntax, variadic FFI syntax, const patterns or const generics.
- Feature-gated surface area: `c_variadic`.
- Const items, const generics, or const patterns may force CTFE or structural-match checks after parsing.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.
- Trait, trait-object, or bound syntax is relevant to parser disambiguation and type checking.

## Control Flow
- rustc parses the crate, applies UI-test directives, and either reaches later compiler phases or emits annotated parse/lex diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `main`, fn `f1_1`, fn `f1_2`, fn `f1_3`, fn `f2_1`, fn `f2_2`.
- Focused constructs in the file include range patterns, foreign/unsafe syntax, variadic FFI syntax, const patterns or const generics.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `c_variadic`.
- Crate or item attributes observed include: `allow(anonymous_parameters)`.

## Integration Points
- Integrates with rustc lexer/parser recovery, AST lowering entry points for item/type/pattern/expression grammar, and UI stderr normalization.

## Risks
- Parser recovery, token splitting, delimiter matching, and diagnostic span changes can alter the expected UI output.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=33.
- Representative annotated diagnostics: ERROR ``...` is not supported for non-extern functions`; ERROR ``...` is not supported for non-extern functions`; ERROR ``...` is not supported for `extern "Rust"` functions`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
