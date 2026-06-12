# Research: sources/rust/compiler/rustc_hir_analysis/src/variance/terms.rs

## Purpose

This file defines the internal term language used by variance inference and performs the first crate pass that assigns inference variables to item generic parameters.

## Important APIs and Data Structures

- `VarianceTermPtr<'a>` is an arena reference to a `VarianceTerm`.
- `InferredIndex(pub usize)` identifies a variance variable.
- `VarianceTerm` has `ConstantTerm`, `TransformTerm`, and `InferredTerm` forms.
- `TermsContext` carries `TyCtxt`, the term arena, hardcoded lang item variance entries, the `inferred_starts` map, and the flat `inferred_terms` vector.
- `determine_parameters_to_be_inferred` scans crate HIR items and calls `add_inferreds_for_item` where variance should be inferred.
- `lang_items` records local hardcoded variance for `PhantomData` and `UnsafeCell`.
- `add_inferreds_for_item` allocates one inferred term for each generic parameter of an item.

## Control Flow

The first pass starts with an empty `TermsContext`, seeded with hardcoded lang item variance metadata. It iterates `tcx.hir_crate_items(()).definitions()` and selects structs, unions, enums, enum/struct constructors, functions, associated functions, and lazy type aliases. For each selected item with generics, it records the current flat vector length as that item's start index, asserts the item was not already added, and extends the vector with arena-allocated `InferredTerm` nodes.

## Dependencies

This file depends on `DroplessArena`, HIR crate item iteration, `DefKind` classification, `LocalDefIdMap`, `TyCtxt::generics_of`, `TyCtxt::type_alias_is_lazy`, `TyCtxt::adt_def`, and rustc lang item lookup.

## Integration Points

`TermsContext` is consumed by constraint gathering and solving. The contiguous layout promised by `add_inferreds_for_item` is later used by `solve.rs` to slice solved variances back into per-item arrays. The hardcoded lang item entries are applied during solver initialization.

## Risks

The item filter determines the inference universe. Missing a relevant `DefKind` prevents later constraints from addressing its generics; adding an unsupported item could create meaningless variance results. The start-index invariant is critical because later code assumes all generic params for an item occupy a continuous range. Lang item hardcoding must match language semantics: `PhantomData<T>` is covariant, while `UnsafeCell<T>` is invariant.

## Test/Build Signals

Signals include successful variance-map creation for crates with ADTs, functions, constructors, and lazy aliases; no duplicate insertion assertion failures; and tests covering hardcoded lang item variance. Debug logging from `add_inferreds` can confirm which local definitions receive inference variables.
