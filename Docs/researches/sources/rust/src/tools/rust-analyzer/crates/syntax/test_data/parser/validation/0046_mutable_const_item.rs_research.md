# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/test_data/parser/validation/0046_mutable_const_item.rs

## Purpose
Validation fixture for illegal `mut` after `const` in a const item.

## Important APIs/data structures
Contains `const mut FOO: () = ();`.

## Control flow
`validate_const` skips trivia after the `const` token and emits an error if the next token is `mut`.

## Dependencies
Depends on const item parsing, token traversal, and validation fixture tests.

## Integration points
Directly exercises `validate_const`.

## Risks
If recovery no longer creates an `ast::Const`, the validation may not run.

## Test/build signals
The validation dump must include `const globals cannot be mutable`.
