# Research: sources/rust/tests/ui/macros/macro-def-site-super.rs

## Purpose
This UI test covers `macro-def-site-super` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: `super` in a `macro` refers to the parent module of the macro itself and not its reexport..

## Important APIs/Data Structures
- Custom macro invocations: `macro_def_site_super::public::mac`.
- Function contexts: `main`.

## Control Flow
- Macro invocations such as `macro_def_site_super::public::mac` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- External crates declared in source: `macro_def_site_super`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Name resolution and hygiene regressions may appear only through expanded spans or `$crate` rewriting.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
