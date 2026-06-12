# Research: sources/rust/tests/ui/macros/macro-stability.rs

## Purpose
This UI test covers `macro-stability` in the Rust macro test suite, with emphasis on inline diagnostic expectations, feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: unstable_macro_modern!(); // ERROR use of unstable library feature `unstable_macros`.

## Important APIs/Data Structures
- Local macros: `local_deprecated`, `local_unstable`.
- Custom macro invocations: `deprecated_macro`, `local_deprecated`, `local_unstable`, `local_unstable_modern`, `unstable_macro`, `unstable_macro_modern`.
- Function contexts: `main`.
- Attributes/directives include `feature(decl_macro)`, `feature(staged_api)`, `stable(feature = "rust1", since = "1.0.0")`, `macro_use`, `unstable(feature = "local_unstable", issue = "none")`, `unstable(feature = "local_unstable", issue = "none")`, `stable(feature = "deprecated_macros", since = "1.0.0")`, `deprecated(since = "1.0.0", note = "local deprecation note")`, `macro_export`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `deprecated_macro`, `local_deprecated`, `local_unstable`, `local_unstable_modern`, `unstable_macro`, `unstable_macro_modern` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- External crates declared in source: `unstable_macros`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.
- Nightly feature gates or internal features may need synchronized gate diagnostics.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
