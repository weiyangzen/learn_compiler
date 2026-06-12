# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/test_data/parser/validation/0031_block_inner_attrs.rs

## Purpose
Validation fixture for inner attributes in block-expression positions where they are not allowed.

## Important APIs/data structures
Defines `fn block()` with `let`, `if`, and `while` blocks containing `#![...]` inner attributes and module-doc comments.

## Control flow
`validation_tests` parses the file, and `validation::block::validate_block_expr` emits an error for each disallowed inner attribute.

## Dependencies
Depends on block-expression parsing, `HasAttrs`, and validation fixture comparison.

## Integration points
Directly maps to `syntax/src/validation/block.rs`.

## Risks
Doc-comment attachment or block parent classification changes can alter diagnostic counts/ranges.

## Test/build signals
The matching `.rast` output must contain the expected validation errors.
