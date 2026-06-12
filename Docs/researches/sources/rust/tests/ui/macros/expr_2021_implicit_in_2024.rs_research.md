# Research: sources/rust/tests/ui/macros/expr_2021_implicit_in_2024.rs

## Purpose
This UI test covers `expr_2021_implicit_in_2024` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: Makes sure that a `:expr` fragment matcher defined in a edition 2021 crate; still parses like an `expr_2021` fragment matcher in a 2024 user crate..

## Important APIs/Data Structures
- Custom macro invocations: `expr_2021_implicit::m`.
- Function contexts: `main`.

## Control Flow
- Macro invocations such as `expr_2021_implicit::m` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- External crates declared in source: `expr_2021_implicit`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Edition-specific parsing is sensitive to fragment specifier and compatibility changes.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
