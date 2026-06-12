# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/test_data/parser/validation/0040_illegal_crate_kw_location.rs

## Purpose
Validation fixture for illegal `crate` keyword placement in paths and nested use trees.

## Important APIs/data structures
Contains `use ::crate`, nested `use {crate, foo::{crate::...}}`, and `use hello::crate...` forms.

## Control flow
`validate_path_keywords` checks whether `crate` is at path start and whether nested use-tree prefixes make it illegal.

## Dependencies
Depends on path/use-tree AST structure and validation fixture comparison.

## Integration points
Exercises the `crate` branch of path keyword validation.

## Risks
Use-tree nesting changes can alter `use_prefix` behavior and ranges.

## Test/build signals
`validation_tests` expects errors matching the `.rast` file.
