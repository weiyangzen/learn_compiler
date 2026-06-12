# Research: sources/rust/tests/ui/macros/paths-in-macro-invocations.rs

## Purpose
This UI test covers `paths-in-macro-invocations` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Custom macro invocations: `crate::foo::bar`, `foo::bar`, `two_macros::macro_one`.
- Function contexts: `main`.
- Named items/types: `S`, `T`.
- Attributes/directives include `allow(dead_code)`.

## Control Flow
- Macro invocations such as `crate::foo::bar`, `foo::bar`, `two_macros::macro_one` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- External crates declared in source: `two_macros_rpass as two_macros`.
- Declared modules/crates in source: `foo`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- The main risk is losing the precise parser or macro-expansion invariant encoded by this compact regression test.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
