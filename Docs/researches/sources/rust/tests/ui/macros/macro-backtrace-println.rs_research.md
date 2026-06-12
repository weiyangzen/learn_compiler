# Research: sources/rust/tests/ui/macros/macro-backtrace-println.rs

## Purpose
This UI test covers `macro-backtrace-println` in the Rust macro test suite, with emphasis on inline diagnostic expectations. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: The `format_args!` syntax extension issues errors before code expansion; has completed, but we still need a backtrace..

## Important APIs/Data Structures
- Local macros: `myprint`, `myprintln`.
- Custom macro invocations: `myprint`, `myprintln`.
- Built-in or standard macros exercised: `concat`, `format_args`.
- Function contexts: `main`, `print`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `concat`, `format_args`, `myprint`, `myprintln` drive expansion and diagnostic generation.
- The function item(s) `main`, `print` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.
- Format machinery changes can alter both expansion temporaries and parser diagnostics.
- Relative path and expansion-context changes can break include/module resolution.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
