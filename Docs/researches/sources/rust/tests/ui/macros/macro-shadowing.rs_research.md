# Research: sources/rust/tests/ui/macros/macro-shadowing.rs

## Purpose
This UI test covers `macro-shadowing` in the Rust macro test suite, with emphasis on inline diagnostic expectations. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: ^ Since `foo` is not used outside this expansion, it is not a shadowing error..

## Important APIs/Data Structures
- Local macros: `foo`, `m1`, `m2`, `macro_one`.
- Custom macro invocations: `foo`, `m1`, `m2`.
- Function contexts: `main`.
- Attributes/directives include `allow(unused_macros)`, `macro_use(macro_two)`, `macro_use`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `foo`, `m1`, `m2` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- External crates declared in source: `two_macros as __`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
