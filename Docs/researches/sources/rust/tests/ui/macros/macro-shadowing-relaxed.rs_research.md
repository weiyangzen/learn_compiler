# Research: sources/rust/tests/ui/macros/macro-shadowing-relaxed.rs

## Purpose
This UI test covers `macro-shadowing-relaxed` in the Rust macro test suite, with emphasis on feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: OK, both `m` and `from_prelude` are macro-expanded,; but no more macro-expanded than their counterpart from outer scope..

## Important APIs/Data Structures
- Local macros: `from_prelude`, `my_include`.
- Custom macro invocations: `from_prelude`, `m`, `my_include`.
- Function contexts: `inner`, `main`.
- Attributes/directives include `feature(decl_macro)`, `macro_use(from_prelude)`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `from_prelude`, `m`, `my_include` drive expansion and diagnostic generation.
- The function item(s) `inner`, `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Relative path and expansion-context changes can break include/module resolution.
- Nightly feature gates or internal features may need synchronized gate diagnostics.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
