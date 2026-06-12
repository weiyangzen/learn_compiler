# Research: sources/rust/tests/ui/macros/macro-expansion-tests.rs

## Purpose
This UI test covers `macro-expansion-tests` in the Rust macro test suite, with emphasis on inline diagnostic expectations. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: should be able to use a bound identifier as a literal in a macro definition:.

## Important APIs/Data Structures
- Local macros: `foo`, `m`.
- Custom macro invocations: `foo`, `m`.
- Function contexts: `f`, `g`, `macro_tokens_should_match`, `main`, `self_macro_parsing`.
- Attributes/directives include `allow(unused_macros)`, `macro_use`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `foo`, `m` drive expansion and diagnostic generation.
- The function item(s) `f`, `g`, `macro_tokens_should_match`, `main`, `self_macro_parsing` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- Declared modules/crates in source: `macros_cant_escape_fns`, `macros_cant_escape_mods`, `f`, `macros_can_escape_flattened_mods_test`, `f`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
