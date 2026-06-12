# Research: sources/rust/tests/ui/macros/macro-literal.rs

## Purpose
This UI test covers `macro-literal` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: Struct with doc comment passed via $literal; Cases where 'literal' catches.

## Important APIs/Data Structures
- Local macros: `catch_range`, `match_attr`, `match_produced_attr`, `mtester`, `mtester_dbg`, `only_expr`, `pat_match`, `test_user`, `two_negative_literals`.
- Custom macro invocations: `catch_range`, `match_attr`, `match_produced_attr`, `mtester`, `mtester_dbg`, `only_expr`, `pat_match`, `test_user`, `two_negative_literals`.
- Built-in or standard macros exercised: `assert_eq`, `format`.
- Function contexts: `main`.
- Named items/types: `ExprProduced`, `LiteralProduced`.
- Attributes/directives include `allow(unused_macro_rules)`, `doc = $lit`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `assert_eq`, `catch_range`, `format`, `match_attr`, `match_produced_attr`, `mtester`, `mtester_dbg`, `only_expr`, ...` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Format machinery changes can alter both expansion temporaries and parser diagnostics.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
