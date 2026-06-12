# Research: sources/rust/tests/ui/macros/stmt_expr_attr_macro_parse.rs

## Purpose
This UI test covers `stmt_expr_attr_macro_parse` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Local macros: `m`, `n`.
- Custom macro invocations: `m`, `n`.
- Built-in or standard macros exercised: `assert_eq`.
- Function contexts: `main`.
- Attributes/directives include `allow(unused_macro_rules)`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `assert_eq`, `m`, `n` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Relative path and expansion-context changes can break include/module resolution.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
