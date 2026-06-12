# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/test_data/parser/validation/0224_dangling_dyn.rs

## Purpose
Validation fixture for a `dyn` trait object with no trait bound.

## Important APIs/data structures
Contains `fn f(_: &dyn) {}`.

## Control flow
`validate_trait_object_ty` inspects the `DynTraitType` bound list and emits an object-type requirement error when no bound has a type.

## Dependencies
Depends on dyn trait type recovery and validation tests.

## Integration points
Exercises dangling `dyn` validation.

## Risks
Parser recovery around incomplete `dyn` controls whether the validator sees the node.

## Test/build signals
Expected error output is checked through the `.rast` fixture.
