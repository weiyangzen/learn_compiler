# Research: sources/rust/tests/ui/macros/issue-84632-eager-expansion-recursion-limit.rs

## Purpose
This UI test covers `issue-84632-eager-expansion-recursion-limit` in the Rust macro test suite, with emphasis on inline diagnostic expectations. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: Regression test for #84632: Recursion limit is ignored; for builtin macros that eagerly expands..

## Important APIs/Data Structures
- Local macros: `a`.
- Custom macro invocations: `a`.
- Built-in or standard macros exercised: `concat`.
- Function contexts: `main`.
- Attributes/directives include `recursion_limit = "15"`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `a`, `concat` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.
- Expansion recursion behavior is sensitive to limits and eager-expansion scheduling.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
