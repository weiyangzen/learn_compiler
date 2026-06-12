# Research: sources/rust/compiler/rustc_mir_build/src/builder/matches/user_ty.rs

## Purpose
`matches/user_ty.rs` provides a stack-friendly representation for user type projections while traversing THIR patterns. It delays construction of `UserTypeProjections` so pattern traversal can extend a lightweight linked chain instead of cloning a partially built projection vector at every subpattern.

## Important APIs/Data Structures
- `UserTypeIndices` is a small-vector of `UserTypeAnnotationIndex` values, optimized for the common case of only a few user-written types per pattern node.
- `ProjectedUserTypesOp` records projection-building operations: pushing base user types, indexing, subslicing, dereferencing, field projection, and variant field projection.
- `ProjectedUserTypesNode<'a>` is either `None` or a `Chain` node with a parent pointer and one operation.
- `push_user_types()` starts or extends a chain with one or more base user type annotations.
- `index()`, `subslice()`, `deref()`, `leaf()`, and `variant()` lazily append projection operations when a chain is already active.
- `build_user_type_projections()` materializes the chain into boxed `UserTypeProjections`.

## Control Flow
Pattern traversal begins with `ProjectedUserTypesNode::None`. When a pattern node contains explicit user type ascriptions, `push_user_types()` creates a non-empty chain. As traversal descends through arrays, slices, dereferences, structs, tuples, or enum variants, helper methods append the corresponding projection operation only if there is already a base user type to project from. This avoids building projection data for patterns that have no user-written type annotations.

When a binding is declared, `build_user_type_projections()` checks for `None` and returns no data immediately. For an active chain, it collects operations from child to parent, verifies the oldest operation is `PushUserTypes`, then replays operations from parent to child. Each base annotation becomes a `UserTypeProjection`; later operations append MIR `ProjectionElem`s such as `Index`, `Subslice`, `Deref`, `Field`, and `Downcast` plus `Field`.

## Dependencies
- `rustc_middle::mir::{ProjectionElem, UserTypeProjection, UserTypeProjections}` for the final MIR data.
- `rustc_middle::ty::{AdtDef, UserTypeAnnotationIndex}` for enum/struct variant metadata and base annotation indices.
- `rustc_abi::{FieldIdx, VariantIdx}` and `rustc_span::Symbol` for projection identity.
- `rustc_data_structures::smallvec::SmallVec` for compact inline storage.

## Integration Points
- Used by `Builder::visit_primary_bindings_special()` in `matches/mod.rs`.
- Receives base annotation indices pushed into `Builder::canonical_user_type_annotations`.
- Produces the optional `user_ty` field passed into `declare_binding()`.
- Encodes pattern descent consistently with pattern forms such as slices, tuple/struct leaves, deref patterns, and enum variants.

## Risks
- Projection order is critical: operations are stored from child to parent and must be replayed in reverse to match the source pattern path.
- `maybe_push()` intentionally drops projection operations while the chain is `None`; changing this could allocate irrelevant type projections for unannotated patterns.
- Variant projections include both downcast and field access; missing either would point user type metadata at the wrong place.
- The code assumes a non-empty chain starts with `PushUserTypes`; violating that invariant triggers assertions.
- `Subslice` uses `from_end: true`, so incorrect `from` or `to` propagation from pattern traversal would misrepresent slice type ascriptions.

## Test/Build Signals
- Build failures would appear as type mismatches in MIR user type projection construction or invalid imports.
- Useful compiler tests include user type ascriptions on bindings nested under arrays, slices, derefs, structs, tuples, enum variants, and multiple ascriptions on one pattern.
- MIR dumps or borrow-check diagnostics involving user type annotations can reveal wrong projection paths.
