# Research: sources/rust/tests/ui/macros/macro-backtrace-complex.rs

## Purpose
This UI test covers `macro-backtrace-complex` in the Rust macro test suite, with emphasis on inline diagnostic expectations. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: Test the unstable command-line flag (-Z macro-backtrace) to enable detailed macro backtraces; across nested local and external macros..

## Important APIs/Data Structures
- Local macros: `pong`.
- Custom macro invocations: `deep`, `ping`, `pong`.
- Function contexts: `main`.
- Named items/types: `syntax`.
- Attributes/directives include `macro_use`, `allow(non_camel_case_types)`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `deep`, `ping`, `pong` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- External crates declared in source: `ping`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.
- Expansion recursion behavior is sensitive to limits and eager-expansion scheduling.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
