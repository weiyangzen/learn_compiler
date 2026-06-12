# Research: sources/rust/tests/ui/macros/issue-98466-allow.rs

## Purpose
This UI test covers `issue-98466-allow` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Built-in or standard macros exercised: `format`, `println`.
- Function contexts: `main`.
- Attributes/directives include `allow(named_arguments_used_positionally)`.

## Control Flow
- Macro invocations such as `format`, `println` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Format machinery changes can alter both expansion temporaries and parser diagnostics.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
