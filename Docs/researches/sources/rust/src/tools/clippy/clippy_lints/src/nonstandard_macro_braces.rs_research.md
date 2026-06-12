# Research: sources/rust/src/tools/clippy/clippy_lints/src/nonstandard_macro_braces.rs

## Purpose
Checks that configured common macros use conventional delimiter pairs, such as `vec![...]` and `println!(...)`.

## Important APIs/data structures
`MacroBraces` stores the macro-to-delimiter map and a `done` set of callsite spans to avoid duplicate diagnostics. `MacroInfo` stores the callsite span, source snippet, observed opening delimiter, and desired delimiter pair.

## Control flow
The early lint checks items, statements, expressions, and types. `is_offending_macro` walks expansion contexts, finds bang macro invocations in the configured map, reads callsite source, compares delimiters, filters nested non-local expansions, and avoids repeats. `emit_help` rebuilds the macro invocation with desired delimiters and optionally adds a semicolon when replacing `{}` in expression statements.

## Dependencies
Uses early AST lint hooks, expansion hygiene data, source text extraction, Clippy config `standard_macro_braces`, and rustc macro kind metadata.

## Integration points
Runs before late HIR analysis because delimiter information is tied to macro callsites and expansion contexts.

## Risks
Source reconstruction assumes a simple `name!delimited_tokens` callsite. Nested macro expansions and local macro definitions require careful filtering. Semicolon insertion is needed to preserve statement behavior after changing braces.

## Test/build signals
Tests should cover default macros, configured overrides, item/stmt/expr/type positions, semicolon preservation, nested macros, local macros, duplicate suppression, and rustfix.
