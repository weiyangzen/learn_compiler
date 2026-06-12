# Research: sources/rust/compiler/rustc_traits/src/dropck_outlives.rs

## Purpose
This file provides drop-check outlives queries and destructor-check constraints for ADTs. These constraints ensure values do not get dropped while containing references that could be invalid.

## Important APIs/Data Structures
Providers are `dropck_outlives` and `adt_dtorck_constraint`. They work with `CanonicalDropckOutlivesGoal`, `DropckOutlivesResult`, `DropckConstraint`, and `NoSolution`.

## Control Flow
`dropck_outlives` enters a canonical trait query and delegates to `compute_dropck_outlives_inner`. `adt_dtorck_constraint` handles special cases for `ManuallyDrop` and `PhantomData`, otherwise walks all fields, computes per-field destructor constraints, appends explicit destructor constraints, deduplicates outlives and dtorck type vectors, and arena-allocates the result.

## Dependencies
The file depends on `rustc_trait_selection::traits::query::dropck_outlives`, canonical inference query helpers, `TyCtxt` ADT metadata, and `FxHashSet` for deduplication.

## Integration Points
`provide` registers `dropck_outlives` and `adt_dtorck_constraint`. Borrow checking, drop elaboration, and type checking depend on these constraints when validating generic drop implementations.

## Risks
Incorrect special casing for `PhantomData` or `ManuallyDrop` changes dropck semantics. Missing deduplication can cause redundant obligations, while missing field traversal can permit unsound destructor behavior.

## Test/Build Signals
Rustc UI tests for dropck, `PhantomData`, destructor outlives, and generic drop impls are the main behavioral signals. Query build signals are successful canonical response allocation and no `ManuallyDrop` delayed ICE path.
