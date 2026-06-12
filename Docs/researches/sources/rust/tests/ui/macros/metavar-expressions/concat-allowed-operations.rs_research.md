# Research: sources/rust/tests/ui/macros/metavar-expressions/concat-allowed-operations.rs

## Purpose
This UI test covers `concat-allowed-operations` in the Rust macro test suite, with emphasis on feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Local macros: `combinations`, `create_things`, `int_struct`, `many_idents`, `valid_tts`, `without_dollar_sign_is_an_ident`.
- Custom macro invocations: `combinations`, `create_things`, `int_struct`, `many_idents`, `valid_tts`, `without_dollar_sign_is_an_ident`.
- Built-in or standard macros exercised: `assert_eq`.
- Function contexts: `main`.
- Attributes/directives include `allow(dead_code, non_camel_case_types, non_upper_case_globals, unused_variables)`, `feature(macro_metavar_expr_concat)`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `assert_eq`, `combinations`, `create_things`, `int_struct`, `many_idents`, `valid_tts`, `without_dollar_sign_is_an_ident` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Nightly feature gates or internal features may need synchronized gate diagnostics.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
