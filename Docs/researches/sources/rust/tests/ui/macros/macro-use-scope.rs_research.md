# Research: sources/rust/tests/ui/macros/macro-use-scope.rs

## Purpose
This UI test covers `macro-use-scope` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Local macros: `m`.
- Custom macro invocations: `m`, `macro_one`, `macro_two`.
- Function contexts: `f`, `g`, `main`.
- Attributes/directives include `allow(unused)`, `macro_use(macro_one)`, `macro_use(macro_two)`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `m`, `macro_one`, `macro_two` drive expansion and diagnostic generation.
- The function item(s) `f`, `g`, `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- External crates declared in source: `two_macros`, `two_macros as _two_macros`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- The main risk is losing the precise parser or macro-expansion invariant encoded by this compact regression test.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
