# Research: sources/rust/tests/ui/macros/macro-stability-rpass.rs

## Purpose
This UI test covers `macro-stability-rpass` in the Rust macro test suite, with emphasis on feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Local macros: `local_unstable`.
- Custom macro invocations: `local_unstable`, `unstable_macro`.
- Function contexts: `main`.
- Attributes/directives include `unstable(feature = "one_two_three_testing", issue = "none")`, `feature(staged_api, unstable_macros, local_unstable)`, `macro_use`, `unstable(feature = "local_unstable", issue = "none")`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `local_unstable`, `unstable_macro` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Nightly feature gates or internal features may need synchronized gate diagnostics.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
