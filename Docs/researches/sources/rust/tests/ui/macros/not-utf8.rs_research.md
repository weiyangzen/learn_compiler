# Research: sources/rust/tests/ui/macros/not-utf8.rs

## Purpose
This UI test covers `not-utf8` in the Rust macro test suite, with emphasis on inline diagnostic expectations. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Built-in or standard macros exercised: `include`.
- Function contexts: `foo`.

## Control Flow
- Macro invocations such as `include` drive expansion and diagnostic generation.
- The function item(s) `foo` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- Include-style paths in source: `not-utf8.bin`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.
- Relative path and expansion-context changes can break include/module resolution.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
