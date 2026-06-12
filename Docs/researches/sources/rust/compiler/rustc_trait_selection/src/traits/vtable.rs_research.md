# Research: sources/rust/compiler/rustc_trait_selection/src/traits/vtable.rs

## Purpose
This file computes trait object vtable shape for dyn-compatible traits, including metadata entries, method entries, and supertrait vptr slots needed for trait upcasting. It provides query implementations for own vtable entries, full vtable entries, first method slots, and supertrait vtable slots.

## Important APIs/Data Structures
`VtblSegment` models either the common metadata/drop/size/align segment or a trait-owned segment with `trait_ref` and `emit_vptr`. `prepare_vtable_segments` walks the supertrait graph and feeds ordered segments to a visitor. Query providers include `own_existential_vtable_entries`, `vtable_entries`, `first_method_vtable_slot`, and `supertrait_vtable_slot`.

## Control Flow
`prepare_vtable_segments_inner` emits `MetadataDSA`, then performs a stack-based traversal of explicit super predicates. It tracks visited trait predicates to turn the supertrait graph into non-overlapping emission slices. `vtable_entries` consumes these segments, expands own methods into `VtblEntry::Method` or `VtblEntry::Vacant`, and optionally appends `VtblEntry::TraitVPtr`. The slot queries replay the same segment order while accumulating offsets.

## Dependencies
The implementation depends on `TyCtxt` query APIs, `PredicateSet`, `ty::elaborate::supertrait_def_ids`, `is_vtable_safe_method`, `impossible_predicates`, `Instance::expect_resolve_for_vtable`, and `TyCtxt::COMMON_VTABLE_ENTRIES`.

## Integration Points
The `provide` function installs vtable-related providers into `rustc_middle::query::Providers`. Codegen and unsizing/upcasting rely on these offsets and entries matching the object layout emitted for `dyn Trait`.

## Risks
The segment ordering is subtle for diamond and multiple-supertrait graphs. Incorrect visited-set behavior or vptr emission can break zero-cost prefix upcasts, point method calls at the wrong slot, or produce ABI-incompatible vtables. Normalization uses fully monomorphized typing environments, so malformed trait hierarchies are mostly handled by delayed bugs rather than local recovery.

## Test/Build Signals
Useful signals are rustc UI tests around trait upcasting, dyn dispatch, object safety, impossible predicates on methods, and diamond supertraits. Build-time signals include successful `rustc_trait_selection` query registration and no ICEs in vtable slot lookups.
