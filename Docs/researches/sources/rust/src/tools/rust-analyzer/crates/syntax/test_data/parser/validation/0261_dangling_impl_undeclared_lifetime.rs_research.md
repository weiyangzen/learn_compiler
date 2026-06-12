# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/test_data/parser/validation/0261_dangling_impl_undeclared_lifetime.rs

## Purpose
Validation fixture for `impl` trait syntax with a lifetime plus `Sized`, covering a dangling/undeclared-lifetime edge case.

## Important APIs/data structures
Contains `fn f(_: &impl 'a + Sized) {}`.

## Control flow
Validation sees an `ImplTraitType` under a reference. Because `Sized` is a type bound, this differs from lifetime-only/no-bound cases while still exercising malformed lifetime recovery.

## Dependencies
Depends on impl trait bound-list parsing and validation output comparison.

## Integration points
Covers `validate_impl_object_ty` and `validate_impl_object_ty_plus` edge behavior.

## Risks
Small AST changes can move this between parser-only, no-bound, or ambiguity diagnostics.

## Test/build signals
The `.rast` file records the expected parser/validation dump.
