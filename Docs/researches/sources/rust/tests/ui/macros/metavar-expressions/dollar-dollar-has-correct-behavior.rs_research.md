# Research: sources/rust/tests/ui/macros/metavar-expressions/dollar-dollar-has-correct-behavior.rs

## Purpose
This UI test covers `dollar-dollar-has-correct-behavior` in the Rust macro test suite, with emphasis on feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Local macros: `nested`.
- Custom macro invocations: `a`, `b`, `nested`.
- Built-in or standard macros exercised: `assert_eq`, `stringify`.
- Function contexts: `main`.
- Attributes/directives include `feature(macro_metavar_expr)`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `a`, `assert_eq`, `b`, `nested`, `stringify` drive expansion and diagnostic generation.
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
