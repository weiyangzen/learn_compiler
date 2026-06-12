# Research: sources/rust/tests/ui/macros/macro-hygiene-scope-15167.rs

## Purpose
This UI test covers `macro-hygiene-scope-15167` in the Rust macro test suite, with emphasis on inline diagnostic expectations. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: ! Regression test for https://github.com/rust-lang/rust/issues/15167; macro f should not be able to inject a reference to 'n'..

## Important APIs/Data Structures
- Local macros: `f`.
- Custom macro invocations: `f`.
- Built-in or standard macros exercised: `println`.
- Function contexts: `main`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `f`, `println` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.
- Name resolution and hygiene regressions may appear only through expanded spans or `$crate` rewriting.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
