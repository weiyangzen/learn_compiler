# Research: sources/rust/compiler/rustc_trait_selection/src/traits/query/type_op/normalize.rs

## Purpose

`type_op/normalize.rs` implements NLL type operations for normalizing selected foldable values. It provides both shallow `Normalize<T>` and `DeeplyNormalize<T>` query type ops, with fast paths for alias-free values and local next-solver deep normalization.

## Important APIs/Data Structures

- Re-exported query keys:
  - `Normalize<T>`
  - `DeeplyNormalize<T>`
- `QueryTypeOp` implementations for both keys.
- `Normalizable<'tcx>` trait maps Rust types to their concrete tcx type-op normalization query.
- `Normalizable` implementations exist for:
  - `Ty<'tcx>`
  - `ty::Clause<'tcx>`
  - `ty::PolyFnSig<'tcx>`
  - `ty::FnSig<'tcx>`
  - `ty::PolyTypeOutlivesPredicate<'tcx>` as an unreachable compatibility impl.

## Control Flow

Both `Normalize<T>` and `DeeplyNormalize<T>` return immediately when the value has no aliases. Otherwise, `Normalize<T>::perform_query` delegates to `T::type_op_method`, which calls the appropriate tcx query for that `T`.

`DeeplyNormalize<T>::perform_query` adapts its canonical key into a `Normalize<T>` key and then calls the same `type_op_method`. This means old-solver deep normalization relies on the provider behind the normal normalize type-op query for the supported value shape.

For the next solver, both operations run locally through `ocx.deeply_normalize` with a dummy span-based cause and convert errors to `NoSolution`.

## Dependencies

- Uses `QueryTypeOp` from `type_op/mod.rs`.
- Uses `ObligationCtxt::deeply_normalize` and `Unnormalized::new_wip`.
- Uses tcx queries `type_op_normalize_ty`, `type_op_normalize_clause`, `type_op_normalize_poly_fn_sig`, and `type_op_normalize_fn_sig`.
- Requires normalized values to implement `Normalizable`, which includes `Debug`, `TypeFoldable`, `Lift`, and `Copy`.

## Integration Points

- Used by NLL type-op callers that need normalized types, clauses, or function signatures plus region constraints.
- The fast path reduces overhead for values without aliases.
- The next-solver implementation participates in the local type-op execution path defined by `type_op/mod.rs`.

## Risks

- `has_aliases` controls the fast path. If a value can require normalization without reporting aliases, this would incorrectly skip work.
- The old-solver `DeeplyNormalize` adapter maps to the same query method as `Normalize`; provider semantics must supply the expected depth.
- `PolyTypeOutlivesPredicate` only exists to satisfy trait bounds and must not be called under the old solver.
- Local next-solver deep normalization can generate obligations and region constraints that must be scraped by the surrounding framework.

## Test/Build Signals

- NLL normalization tests for types, clauses, and fn signatures exercise this module.
- Next-solver comparisons should cover alias and alias-free fast-path behavior.
- Any call into the `PolyTypeOutlivesPredicate` `type_op_method` will panic through `unreachable!`, signaling an invalid old-solver path.
