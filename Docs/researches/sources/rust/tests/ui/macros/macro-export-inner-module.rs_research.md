# Research: sources/rust/tests/ui/macros/macro-export-inner-module.rs

## Purpose
This UI test covers `macro-export-inner-module` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Custom macro invocations: `foo`.
- Built-in or standard macros exercised: `assert_eq`.
- Function contexts: `main`.
- Attributes/directives include `macro_use`.

## Control Flow
- Macro invocations such as `assert_eq`, `foo` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- External crates declared in source: `macro_export_inner_module`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- The main risk is losing the precise parser or macro-expansion invariant encoded by this compact regression test.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
