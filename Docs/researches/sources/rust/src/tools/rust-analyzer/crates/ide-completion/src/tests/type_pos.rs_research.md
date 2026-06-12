# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/tests/type_pos.rs

## Purpose
This file tests completions in type positions: field types, tuple struct fields, return types, missing `->` recovery, inferred type snippets, generic arguments, associated type arguments, const/type generic separation, impl-trait blocks, and stability-gated type candidates.

## Important APIs/data structures
The tests use `expect_test::expect` with `check`, `check_edit`, and `check_with_base_items`. Fixtures cover type syntax, reference types, function return and parameter types, closure parameter/return inference, const/static inferred types, trait generic arguments, associated type bindings, const parameters, lifetimes, enum path type positions, and impl trait contexts.

## Control flow
The harness computes completions at `$0` in type-like contexts and snapshots candidates or edit effects. Several tests intentionally omit the thin arrow in a function return type to verify parser recovery and automatic edit insertion. Later tests exercise generic argument ordering and whether type, const, and lifetime parameters are suggested in the correct slots.

## Dependencies
The file depends on parser recovery for incomplete types, HIR expected-type inference, generic parameter metadata, trait and associated type resolution, path completion, stability filtering, and snippet/edit insertion. It also depends on local-scope filtering so local items do not leak into type positions where they are invalid.

## Integration points
Type-position completion is shared across function signatures, struct definitions, generic argument lists, trait bounds, and impl-trait declarations. These tests connect completion context analysis with type inference and generic-definition metadata.

## Risks
Missing-arrow recovery is a major risk because a parser change can alter both completions and edit placement. Generic argument tests are sensitive to ordering among lifetimes, types, consts, and associated types. Expected-type inference must avoid suggesting types that are not visible or not in scope. Stability filtering must apply consistently to type positions.

## Test/build signals
Important tests include `record_field_ty`, `tuple_struct_field`, `fn_return_type`, `fn_return_type_missing_thin_arrow*`, inferred type tests, `body_type_pos`, `completes_types_and_const_in_arg_list`, `no_assoc_completion_outside_type_bounds`, associated type argument tests, stable/nightly type tests, `completes_const_and_type_generics_separately`, and impl-trait block tests.
