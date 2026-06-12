# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/test_data/parser/validation/dangling_impl.rs

## Purpose
Validation fixture for `impl` trait syntax with no following trait bound.

## Important APIs/data structures
Contains `fn f(_: impl) {}`.

## Control flow
`validate_impl_object_ty` detects an `ImplTraitType` whose bound list has no type bounds and emits an object-type requirement error.

## Dependencies
Depends on impl-trait AST recovery and validation tests.

## Integration points
Directly exercises dangling `impl` validation.

## Risks
Parser recovery must keep producing an `ImplTraitType`.

## Test/build signals
The validation fixture must match its `.rast` output.
