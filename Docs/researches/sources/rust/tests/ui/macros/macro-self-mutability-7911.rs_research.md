# Research: sources/rust/tests/ui/macros/macro-self-mutability-7911.rs

## Purpose
This UI test covers `macro-self-mutability-7911` in the Rust macro test suite, with emphasis on inline diagnostic expectations. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: https://github.com/rust-lang/rust/issues/7911; (Closes #7911) Test that we can use the same self expression.

## Important APIs/Data Structures
- Local macros: `generate_test`.
- Custom macro invocations: `generate_test`.
- Function contexts: `dummy`, `get_immut`, `get_mut`, `main`.
- Named items/types: `Bar`, `Foo`, `FooBar`, `Test`.
- Attributes/directives include `allow(unused_variables)`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `generate_test` drive expansion and diagnostic generation.
- The function item(s) `dummy`, `get_immut`, `get_mut`, `main` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.
- Relative path and expansion-context changes can break include/module resolution.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
