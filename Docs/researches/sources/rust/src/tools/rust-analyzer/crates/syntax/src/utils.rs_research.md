# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/utils.rs

## Purpose
Provides small reusable syntax helpers for higher abstraction layers.

## Important APIs/data structures
`is_raw_identifier(name, edition)` returns true when `name` is a keyword for the edition and is not `self`, `crate`, `super`, or `Self`.

## Control flow
The function delegates keyword detection to `SyntaxKind::from_keyword`, then filters reserved names that cannot be treated as raw identifiers in this context.

## Dependencies
Depends on local `SyntaxKind` and `parser::Edition`.

## Integration points
Useful for code generation or name rendering that must decide whether to prefix an identifier with `r#`.

## Risks
Correctness depends on passing the relevant edition. The hard-coded exclusions must stay aligned with Rust keyword rules.

## Test/build signals
No local tests; likely covered indirectly by name-generation tests.
