# Research: sources/rust/tests/ui/macros/macro-missing-fragment.rs

## Purpose
This UI test covers `macro-missing-fragment` in the Rust macro test suite, with emphasis on inline diagnostic expectations. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: ! Ensure that macros produce an error if fragment specifiers are missing..

## Important APIs/Data Structures
- Local macros: `accidental_dollar_prefix`, `unused_macro`, `used_arm`, `used_macro_unused_arm`.
- Custom macro invocations: `used_arm`, `used_macro_unused_arm`.
- Function contexts: `main`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `used_arm`, `used_macro_unused_arm` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
