# Research: sources/rust/tests/ui/macros/semicolon-in-exprs.rs

## Purpose
This UI test covers `semicolon-in-exprs` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: ! Regression test for https://github.com/rust-lang/rust/issues/156084.; ! This test can probably be removed again once.

## Important APIs/Data Structures
- Local macros: `inner`.
- Custom macro invocations: `semicolon_in_exprs::outer`.
- Function contexts: `main`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `semicolon_in_exprs::outer` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- External crates declared in source: `semicolon_in_exprs`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Edition-specific parsing is sensitive to fragment specifier and compatibility changes.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
