# Research: sources/rust/tests/ui/macros/macros-in-extern.rs

## Purpose
This UI test covers `macros-in-extern` in the Rust macro test suite, with emphasis on feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Local macros: `emits_multiple`, `emits_nothing`, `returns_isize`.
- Custom macro invocations: `emits_multiple`, `emits_nothing`, `returns_isize`, `takes_u32_returns_u32`.
- Built-in or standard macros exercised: `assert_eq`.
- Function contexts: `f1`, `f2`, `main`.
- Attributes/directives include `feature(decl_macro)`, `no_mangle`, `no_mangle`, `link(name = "rust_test_helpers", kind = "static")`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `assert_eq`, `emits_multiple`, `emits_nothing`, `returns_isize`, `takes_u32_returns_u32` drive expansion and diagnostic generation.
- The function item(s) `f1`, `f2`, `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- Declared modules/crates in source: `defs`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Nightly feature gates or internal features may need synchronized gate diagnostics.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
