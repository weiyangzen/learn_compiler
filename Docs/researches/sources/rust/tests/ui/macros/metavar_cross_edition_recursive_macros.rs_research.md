# Research: sources/rust/tests/ui/macros/metavar_cross_edition_recursive_macros.rs

## Purpose
This UI test covers `metavar_cross_edition_recursive_macros` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: This test captures the behavior of macro-generating-macros with fragment; specifiers across edition boundaries..

## Important APIs/Data Structures
- Custom macro invocations: `is_expr_from_2018`, `is_expr_from_2024`, `is_pat_from_2018`, `is_pat_from_2024`, `make_matcher`.
- Built-in or standard macros exercised: `assert`, `dbg`.
- Function contexts: `main`.
- Attributes/directives include `allow(incomplete_features)`.

## Control Flow
- Macro invocations such as `assert`, `dbg`, `is_expr_from_2018`, `is_expr_from_2024`, `is_pat_from_2018`, `is_pat_from_2024`, `make_matcher` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- `use` imports: `metavar_2018::{is_expr_from_2018, is_pat_from_2018, make_matcher}`.
- External crates declared in source: `metavar_2018`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Edition-specific parsing is sensitive to fragment specifier and compatibility changes.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
