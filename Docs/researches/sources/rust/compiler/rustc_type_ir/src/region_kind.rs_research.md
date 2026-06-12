# Research: sources/rust/compiler/rustc_type_ir/src/region_kind.rs

## Purpose

This file defines the shared type-IR representation of regions/lifetimes. It documents the region lattice used by type checking, distinguishes early, late, bound, placeholder, static, inference, erased, and error regions, and provides formatting and nightly stable hashing behavior.

## Important APIs/data structures

- `RegionVid` is a newtype index for region inference variables.
- `RegionKind<I>` is the central enum:
  - `ReEarlyParam` for early-bound region parameters.
  - `ReBound` for regions under a binder.
  - `ReLateParam` for liberated late-bound function parameters.
  - `ReStatic` for `'static`.
  - `ReVar` for region inference variables.
  - `RePlaceholder` for higher-ranked placeholder regions.
  - `ReErased` for erased regions used by selection, MIR, and codegen.
  - `ReError` for diagnostic error recovery.
- The custom `Debug` implementation gives compiler-facing lifetime renderings.
- The nightly `StableHash` implementation intentionally panics on `ReVar`.

## Control flow

There is no algorithmic control flow beyond formatting and hashing. The key behavioral flow is representational: bound regions start as `ReBound`, are instantiated or liberated depending on context, may become `ReLateParam` in function bodies or `RePlaceholder` for higher-ranked reasoning, and `ReVar` is reserved for inference systems that later resolve variables to concrete free regions.

## Dependencies

The file depends on `Interner`, `BoundRegion`, `BoundVarIndexKind`, and `PlaceholderRegion` from the shared type IR. It uses `rustc_index::newtype_index!`, derive macros for generic visiting, and nightly-only encoding/decoding and stable hash derives.

## Integration points

`RegionKind` is consumed throughout type folding, visiting, relation, borrow checking, and trait solving. `region_constraint.rs` checks `RegionKind` to classify placeholder-like regions and compute universe maxima. Stable hashing integrates with query infrastructure, while the panic on `ReVar` enforces that inference variables do not enter stable query keys.

## Risks

Misclassifying late-bound, placeholder, and param regions can make higher-ranked reasoning unsound. `ReBound` values should not escape their binder; many downstream algorithms assume this. Hashing `ReVar` is a hard error, so any query path that fails to resolve or canonicalize inference variables before stable hashing will panic. `ReErased` must remain distinct in diagnostics because it can otherwise be confused with user-named lifetimes.

## Test/build signals

Relevant signals are type-check and trait-solver tests involving early/late lifetime parameters, higher-ranked trait bounds, placeholder leak checking, and stable query hashing. Debug output changes can affect diagnostics snapshots. Nightly feature builds exercise encoding and stable hashing paths; non-nightly builds should still type-check the generic representation.
