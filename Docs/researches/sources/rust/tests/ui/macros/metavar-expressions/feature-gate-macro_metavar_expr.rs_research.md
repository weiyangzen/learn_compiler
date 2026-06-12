# Research: sources/rust/tests/ui/macros/metavar-expressions/feature-gate-macro_metavar_expr.rs

## Purpose
This UI test covers `feature-gate-macro_metavar_expr` in the Rust macro test suite, with emphasis on feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: / Count the number of idents in a macro repetition.; / Count the number of idents in a 2-dimensional macro repetition..

## Important APIs/Data Structures
- Local macros: `count_depth_limits`, `count_idents`, `count_idents_2`, `enumerate_literals`, `enumerate_literals_2`, `make_count_adders`, `make_picker`.
- Custom macro invocations: `count_depth_limits`, `count_idents`, `count_idents_2`, `enumerate_literals`, `enumerate_literals_2`, `first`, `make_count_adders`, `make_picker`, `plus_five`, `plus_one`, `second`.
- Built-in or standard macros exercised: `assert_eq`.
- Function contexts: `main`.
- Attributes/directives include `feature(macro_metavar_expr)`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `assert_eq`, `count_depth_limits`, `count_idents`, `count_idents_2`, `enumerate_literals`, `enumerate_literals_2`, `first`, `make_count_adders`, ...` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Relative path and expansion-context changes can break include/module resolution.
- Nightly feature gates or internal features may need synchronized gate diagnostics.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
