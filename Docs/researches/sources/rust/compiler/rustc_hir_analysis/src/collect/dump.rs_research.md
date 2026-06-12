# Research: sources/rust/compiler/rustc_hir_analysis/src/collect/dump.rs

## Purpose

This file implements internal rustc dump hooks controlled by compiler-only attributes. These hooks emit diagnostics containing hidden opaque types, predicates, item bounds, definition parent chains, and vtable entries. The code is diagnostic/debug infrastructure rather than normal user-facing semantic collection.

## Important APIs and Data Structures

- `opaque_hidden_types(tcx)` emits the hidden type of each opaque when the crate has `#[rustc_dump_hidden_type_of_opaques]`.
- `predicates_and_item_bounds(tcx)` reacts to per-owner `#[rustc_dump_predicates]` and `#[rustc_dump_item_bounds]`.
- `def_parents(tcx)` emits parent `DefId` chains for free items marked with `#[rustc_dump_def_parents]`; it also finds anon consts nested in the item.
- `vtables(tcx)` emits `tcx.vtable_entries` for marked trait impls or type aliases to dyn types.
- `AnonConstFinder` is a local HIR visitor used by `def_parents` to collect nested anon const `LocalDefId`s.

## Control Flow

Each function scans a restricted HIR collection and exits early unless the relevant attribute is present.

`opaque_hidden_types` first checks the crate attribute. It iterates `tcx.hir_crate_items(()).opaques()`, skips required trait method return opaques that do not have hidden bodies, queries `tcx.type_of(id)`, removes work-in-progress normalization wrappers with `skip_norm_wip`, and emits a `TypeOf` diagnostic at the opaque span.

`predicates_and_item_bounds` iterates HIR owners once, reads all attributes, then either emits instantiated explicit-plus-inferred predicates or, for associated types only, emits instantiated item bounds. If `rustc_dump_item_bounds` survives attr checking on a non-associated type, it records a delayed bug.

`def_parents` walks free items with the dump attribute, collects anon consts inside each item with an `intravisit` visitor using `nested_filter::All`, then emits a diagnostic whose notes trace `tcx.opt_parent` upward from each def.

`vtables` accepts either trait impl items or type aliases. For trait impls it checks non-generic arguments, dyn compatibility, and full monomorphized normalization of the impl trait ref before querying entries. For type aliases it normalizes the alias type, requires a dyn type, then builds entries from the principal trait or uses common vtable entries if no principal exists.

## Dependencies

- `rustc_hir` item, opaque, impl, type alias, trait item, and visitor APIs.
- `rustc_middle::ty::TyCtxt`, `TypingEnv`, vtable APIs, type normalization, dynamic type data, and `Unnormalized::skip_norm_wip`.
- Attribute matching through `rustc_hir::find_attr` and symbols from `rustc_span::sym`.
- Diagnostic emission through `tcx.dcx()`.

## Integration Points

- These functions are intended to be called by broader compiler driver/checking phases when dump attributes are enabled.
- They exercise normal collection queries such as `type_of`, `predicates_of`, `item_bounds`, `impl_trait_ref`, and `vtable_entries`, making them useful for UI tests that pin internal query output.
- `def_parents` bridges HIR traversal with `DefId` parent metadata, especially for anon consts that cannot directly carry the dump attribute.

## Risks

- Dump output is diagnostic text, so changes in formatting or ordering can break compiler UI tests.
- `predicates_and_item_bounds` intentionally retrieves all attributes once using a deprecated path to avoid duplicate attr queries; changing this can affect performance or query behavior.
- `vtables` must reject generic or unnormalizable inputs before calling vtable computation. Missing those checks could cause ICEs or misleading dump output.
- Opaque hidden type dumping skips required trait method opaques; if HIR origins change, this skip condition may become stale.

## Test/Build Signals

- UI tests using `#[rustc_dump_hidden_type_of_opaques]`, `#[rustc_dump_predicates]`, `#[rustc_dump_item_bounds]`, `#[rustc_dump_def_parents]`, or `#[rustc_dump_vtable]` directly signal this file.
- Compile-fail tests should cover invalid `rustc_dump_vtable` placement, generic impl/type alias rejection, non-dyn aliases, and non-dyn-compatible traits.
- Any query-cycle or delayed-bug regression while using dump attributes is likely tied to these hooks because they force collection queries for debugging output.
