# Research: sources/rust/tests/ui/macros/metavar-expressions/count-empty-index-arg.rs

## Purpose
This UI test covers `count-empty-index-arg` in the Rust macro test suite, with emphasis on inline diagnostic expectations, feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: Issue: https://github.com/rust-lang/rust/issues/111904; Ensure that a trailing `,` is not interpreted as a `0`..

## Important APIs/Data Structures
- Local macros: `foo`.
- Custom macro invocations: `foo`.
- Function contexts: `main`, `test`.
- Attributes/directives include `feature(macro_metavar_expr)`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `foo` drive expansion and diagnostic generation.
- The function item(s) `main`, `test` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.
- Nightly feature gates or internal features may need synchronized gate diagnostics.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
