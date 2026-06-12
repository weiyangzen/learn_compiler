# Research: sources/rust/tests/ui/parser/ty-path-followed-by-single-colon.rs

## Purpose
Primary source comment: Paths in type contexts may be followed by single colons. In the broader `parser` UI-test area, this test exercises parser and lexer behavior for deliberately narrow syntax cases.
Additional source comments highlight: This means we can't generally assume that the user typo'ed a double colon.; issue: <https://github.com/rust-lang/rust/issues/140227>.

## Important APIs/Data Structures
- Named Rust items in this source: mod `garden`, fn `f`, fn `g`, impl `Take`, fn `h`, fn `i`, mod `to`, trait `somewhere`, trait `Take`, type `path`.
- Trait, trait-object, or bound syntax is relevant to parser disambiguation and type checking.

## Control Flow
- rustc parses the crate, applies UI-test directives, and either reaches later compiler phases or emits annotated parse/lex diagnostics.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: mod `garden`, fn `f`, fn `g`, impl `Take`, fn `h`, fn `i`.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Crate or item attributes observed include: `crate_type = "lib"`, `expect(non_camel_case_types)`, `rustfmt::skip`, `cfg(false)`.

## Integration Points
- Integrates with rustc lexer/parser recovery, AST lowering entry points for item/type/pattern/expression grammar, and UI stderr normalization.

## Risks
- Parser recovery, token splitting, delimiter matching, and diagnostic span changes can alter the expected UI output.

## Test/Build Signals
- Visible UI directives: //@ check-pass.
- No inline `//~` diagnostics are visible; pass/fail intent comes from directives or compile outcome.
- The `check-pass` signal means analysis should succeed without requiring code generation.
