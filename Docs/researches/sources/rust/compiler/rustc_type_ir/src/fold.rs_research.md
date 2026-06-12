# Research: sources/rust/compiler/rustc_type_ir/src/fold.rs

## Purpose

`fold.rs` defines the mutating traversal framework for type IR. A fold consumes a value and returns a rewritten value, supporting both infallible and fallible folders. It is used for operations such as shifting De Bruijn indices and replacing or visiting free regions while preserving interner abstraction.

## Important APIs/Data Structures

- `TypeFoldable<I>` is the general traversal skeleton implemented by values that can be folded.
- `TypeSuperFoldable<I>` is implemented by recursive "types of interest" so custom folders can delegate to default traversal.
- `TypeFolder<I>` defines infallible hooks for binders, types, regions, consts, predicates, and clauses.
- `FallibleTypeFolder<I>` defines equivalent hooks returning `Result`.
- Container impls cover tuples, `Option`, `Result`, `Arc`, `Box`, `Vec`, `ThinVec`, boxed slices, and `IndexVec`.
- `Shifter` implements `shift_vars` and `shift_region`.
- `RegionFolder` implements `fold_regions` and invokes a callback for free regions.

## Control Flow

For ordinary containers, `fold_with` maps over elements. For recursive type-interest values, derived implementations call into folder hooks and may use `super_fold_with` to keep traversing. `fold_arc` optimizes `Arc<T>` folding by making the allocation unique and replacing the inner value in place.

`Shifter` tracks `current_index` while entering binders and shifts only bound vars at or outside that index. `shift_vars` first checks for zero shift or no escaping vars, then folds. `RegionFolder` similarly tracks binder depth and applies its callback only to regions that are free relative to the current binder.

## Dependencies

The module depends on `TypeVisitable` and `TypeVisitableExt` for fast "contains" checks, interner-associated constructors from `inherent::*`, `DebruijnIndex`, `BoundVarIndexKind`, `tracing`, and container types from `rustc_index` and `thin_vec`.

## Integration Points

Folders are a core extension point for substitutions, normalization, binder shifting, region replacement, canonicalization, and solver transformations. Derived `TypeFoldable_Generic` implementations in adjacent files rely on these trait contracts. The functions here are also used by interner-specific implementations to preserve arena/interning invariants while rewriting type IR.

## Risks

Binder accounting is the central correctness risk. Shifting too much captures variables; shifting too little leaves escaping variables invalid. `fold_arc` contains unsafe code and depends on `Arc::make_mut`, `ManuallyDrop`, and raw-pointer casts being used exactly as written. The infallible and fallible APIs must remain behaviorally aligned.

## Test/Build Signals

Signals include higher-ranked type tests, binder shifting around nested `for<>`, region replacement in fn pointers and trait objects, canonicalization tests, Miri or sanitizer coverage for `fold_arc`, and compile failures from derive-generated fold implementations when type-interest hooks change.
