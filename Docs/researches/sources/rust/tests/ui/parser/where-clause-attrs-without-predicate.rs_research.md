# Research: sources/rust/tests/ui/parser/where-clause-attrs-without-predicate.rs

## Purpose
Primary source comment: Regression test for <https://github.com/rust-lang/rust/issues/155073>. In the broader `parser` UI-test area, this test exercises parser and lexer behavior for deliberately narrow syntax cases.

## Important APIs/Data Structures
- Named Rust items in this source: fn `f`, fn `g`.
- Feature-gated surface area: `where_clause_attrs`.

## Control Flow
- rustc parses the crate, applies UI-test directives, and either reaches later compiler phases or emits annotated parse/lex diagnostics.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `f`, fn `g`.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `where_clause_attrs`.
- Crate or item attributes observed include: `crate_type = "lib"`, `cfg(true)`, `cfg(false)`.

## Integration Points
- Integrates with rustc lexer/parser recovery, AST lowering entry points for item/type/pattern/expression grammar, and UI stderr normalization.

## Risks
- Parser recovery, token splitting, delimiter matching, and diagnostic span changes can alter the expected UI output.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=2.
- Representative annotated diagnostics: ERROR `attribute without where predicates`; ERROR `found a documentation comment that doesn't document anything`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
