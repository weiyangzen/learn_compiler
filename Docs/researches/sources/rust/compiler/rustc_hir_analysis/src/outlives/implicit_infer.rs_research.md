# Research: sources/rust/compiler/rustc_hir_analysis/src/outlives/implicit_infer.rs

## Purpose

This module infers implicit outlives predicates for ADTs and lazy type aliases. It discovers header predicates needed for field or alias types to be well formed, such as inferring `T: 'a` from a field `&'a T`, and computes these requirements to a fixed point across item dependencies.

## Important APIs and Data Structures

- `infer_predicates(tcx)` returns `FxIndexMap<DefId, EarlyBinder<RequiredPredicates>>`.
- `insert_required_predicates_to_be_wf` walks a type and inserts outlives requirements required for WF.
- `check_explicit_predicates` instantiates explicit outlives predicates from referenced items.
- `check_inferred_predicates` instantiates already inferred predicates from referenced local items.
- It uses `ExplicitPredicatesMap` and `RequiredPredicates` from sibling modules.

## Control Flow

`infer_predicates` initializes an explicit-predicate cache and an empty global inferred map. It loops until no item gains predicates, visiting all free HIR items each round. For structs, enums, and unions it processes every field type. For lazy type aliases it processes the alias underlying type. New predicates replace the global entry for that item; if the process exceeds the recursion limit it emits a fatal overflow diagnostic.

`insert_required_predicates_to_be_wf` walks every type leaf. References insert `referent: region`; ADTs and free aliases pull in both inferred and explicit predicates; trait objects inspect the principal trait and ignore predicates involving existential `Self`; projections use explicit predicates from the parent trait; inherent associated aliases are currently ignored.

## Dependencies

The module depends on `tcx.hir_free_items`, `def_kind`, `adt_def`, `type_of`, `predicates_of` via `ExplicitPredicatesMap`, generic argument instantiation, type walking, and utility insertion/decomposition in `outlives::utils`.

## Integration Points

`outlives::mod.rs` calls `infer_predicates` from the `inferred_outlives_crate` query and converts the map into `CratePredicatesMap`. The resulting predicates affect `inferred_outlives_of`, param environments, and dump diagnostics.

## Risks

The fixed-point loop depends on monotonic predicate growth and recursion limits. Trait-object `Self` filtering is subtle and intentionally avoids inferring predicates for hidden existential types. Inherent associated type outlives are a known gap. Lazy type aliases participate, but eager aliases do not. Predicate instantiation through aliases and projections can change with normalization and alias-kind changes.

## Test and Build Signals

Important tests include nested ADTs with references, mutually dependent inferred outlives, explicit outlives propagation, trait object predicates involving `Self`, lazy type alias fields, projection fields, and overflow diagnostics. Dump tests using `rustc_dump_inferred_outlives` are direct observability signals.
