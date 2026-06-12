# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/test_data/parser/validation/dangling_impl_reference.rs

## Purpose
Validation fixture for a reference to `impl` with no trait bound.

## Important APIs/data structures
Contains `fn f(_: &impl) {}`.

## Control flow
Reference-type validation sees an `ImplTraitType`, and the general impl-object validator checks the empty type-bound list.

## Dependencies
Depends on reference type AST structure, impl-trait recovery, and validation fixture tests.

## Integration points
Covers interaction between reference-type and dangling `impl` validation.

## Risks
Multiple validators may interact on malformed syntax, making diagnostic order/range sensitive.

## Test/build signals
Expected output is captured in the `.rast` file.
