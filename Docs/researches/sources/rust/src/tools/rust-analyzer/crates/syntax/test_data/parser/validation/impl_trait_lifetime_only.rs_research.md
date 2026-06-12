# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/test_data/parser/validation/impl_trait_lifetime_only.rs

## Purpose
Validation fixture for an `impl` trait type with only a lifetime bound.

## Important APIs/data structures
Contains `fn f(_: &impl 'a) {}`.

## Control flow
`validate_impl_object_ty` filters bounds to those with a type; a lifetime-only list does not satisfy the required trait/type bound.

## Dependencies
Depends on bound-list AST classification and validation tests.

## Integration points
Covers lifetime-only impl-trait validation.

## Risks
Changing bound classification could incorrectly count lifetimes as type bounds.

## Test/build signals
The `.rast` expectation records the intended diagnostic.
