# Research: sources/rust/compiler/rustc_borrowck/src/place_ext.rs

## Purpose
This file adds borrowck-specific extension behavior to MIR `Place`: deciding when a borrow of a place can be ignored because no user action on the original place can invalidate the produced reference.

## Important APIs/Data Structures
- `PlaceExt<'tcx>` is created with `rustc_macros::extension`.
- `PlaceExt::ignore_borrow` checks local invalidation-at-exit state, local mutability, projection dereferences, shared references, raw pointers, and thread-local reference exceptions.
- `LocalsStateAtExit` determines whether immutable locals without storage-dead/move invalidation can skip tracking.

## Control Flow
`ignore_borrow` first handles immutable locals in functions where only some locals are invalidated at exit. If the local has no storage-dead-or-move invalidation and is not mutable, tracking can be skipped. It then walks projections; dereferencing a first-level shared reference usually lets borrowck ignore the borrow unless it is a thread-local reference. Dereferences through raw pointers or shared references deeper in the path are ignored because the original path is copy-like and cannot invalidate the newly created reference.

## Dependencies
The extension depends on MIR place typing (`Place::ty`), local declarations, `Mutability`, HIR mutability, `ProjectionElem::Deref`, and `LocalsStateAtExit`.

## Integration Points
`BorrowSet::build` and borrow collection logic use this kind of decision to avoid tracking irrelevant loans. This reduces false conflicts and dataflow size while preserving tracking for thread-local and local-lifetime-sensitive cases.

## Risks
The function is a precision/soundness boundary: over-ignoring borrows would miss invalidations, while under-ignoring increases false positives or dataflow work. Thread-local references are a special exception because they may be dropped later. Behavior depends on local-declaration flags such as `is_ref_to_thread_local` remaining accurate.

## Test/Build Signals
Shared-reference, raw-pointer, thread-local, and local-return borrow tests are the main behavioral signals. Borrow-set size or performance-sensitive tests may also catch regressions if many ignorable borrows begin being tracked.
