# Research: sources/rust/tests/ui/macros/empty-comment.rs

## Purpose
This UI test covers `empty-comment` in the Rust macro test suite, with emphasis on inline diagnostic expectations. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: `/**/` was previously regarded as a doc comment because it starts with `/**` and ends with `*/`.; This could break some internal logic that assumes the length of a doc comment is at least 5,.

## Important APIs/Data Structures
- Local macros: `one_arg_macro`.
- Custom macro invocations: `one_arg_macro`.
- Built-in or standard macros exercised: `concat`, `print`.
- Function contexts: `main`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `concat`, `one_arg_macro`, `print` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
