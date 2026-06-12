# Research: sources/rust-clippy/clippy_lints/src/nonstandard_macro_braces.rs

## Purpose
Checks configured common macros for conventional delimiter use, such as `vec![...]` rather than `vec!{...}`.

## Important APIs/Data Structures
`MacroBraces` stores a macro-name to delimiter-pair map and a `done` set of call-site spans to avoid duplicate reports. `MacroInfo` carries call-site span, snippet, old opening delimiter, and desired delimiters.

## Control Flow
The early lint checks items, statements, expressions, and types. `is_offending_macro` walks expansion contexts, finds bang macro calls in the configured map, extracts the invocation source, verifies the existing delimiter differs, and rejects already-reported or unsuitable nested calls. `emit_help` reconstructs the macro call with the configured delimiters and adds a semicolon when changing statement-position brace macros would otherwise lose an implicit semicolon.

## Dependencies
Uses Clippy config `standard_macro_braces`, source-text spans, rustc hygiene expansion data, early AST nodes, and `DefId::is_local`.

## Integration Points
Default conventions are merged with user configuration, where user entries override built-ins.

## Risks
Source reconstruction assumes a simple `name!delimited` invocation. Nested macro hygiene and semicolon preservation are the primary edge cases.

## Test/Build Signals
Tests should cover defaults, config overrides, item/stmt/expr/type positions, semicolon insertion, nested/local macros, duplicate suppression, and rustfix output.
