# Research: sources/rust/tests/ui/macros/return_from_external_macro.rs

## Purpose
This UI test covers `return_from_external_macro` in the Rust macro test suite, with emphasis on inline diagnostic expectations, feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Custom macro invocations: `ret_from_ext::foo`.
- Function contexts: `foo`, `main`.
- Attributes/directives include `feature(super_let)`.

## Control Flow
- Macro invocations such as `ret_from_ext::foo` drive expansion and diagnostic generation.
- The function item(s) `foo`, `main` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- External crates declared in source: `ret_from_ext`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.
- Name resolution and hygiene regressions may appear only through expanded spans or `$crate` rewriting.
- Nightly feature gates or internal features may need synchronized gate diagnostics.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
