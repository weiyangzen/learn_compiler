# Research: sources/rust/tests/ui/macros/macro-crate-use.rs

## Purpose
This UI test covers `macro-crate-use` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Local macros: `increment`.
- Custom macro invocations: `increment`.
- Built-in or standard macros exercised: `assert_eq`.
- Function contexts: `increment`, `main`.
- Attributes/directives include `macro_export`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `assert_eq`, `increment` drive expansion and diagnostic generation.
- The function item(s) `increment`, `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- `use` imports: `$crate::increment`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Name resolution and hygiene regressions may appear only through expanded spans or `$crate` rewriting.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
