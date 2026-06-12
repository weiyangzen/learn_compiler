# Research: sources/rust/tests/ui/macros/macro-nested_expr.rs

## Purpose
This UI test covers `macro-nested_expr` in the Rust macro test suite, with emphasis on feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Local macros: `define_f`.
- Custom macro invocations: `define_f`, `m`.
- Built-in or standard macros exercised: `concat`, `stringify`.
- Function contexts: `f`, `main`.
- Named items/types: `S`.
- Attributes/directives include `feature(decl_macro)`, `allow(dead_code)`, `doc = $inner_str`, `export_name = $name`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `concat`, `define_f`, `m`, `stringify` drive expansion and diagnostic generation.
- The function item(s) `f`, `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Nightly feature gates or internal features may need synchronized gate diagnostics.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
