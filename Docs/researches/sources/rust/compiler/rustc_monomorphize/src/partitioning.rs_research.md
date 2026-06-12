# Research: sources/rust/compiler/rustc_monomorphize/src/partitioning.rs

## Purpose

`partitioning.rs` turns the complete set of collected monomorphized items for a crate into deterministic codegen units (CGUs). It balances incremental reuse, LLVM optimization quality, symbol visibility/internalization, and diagnostic/statistics output for monomorphization.

## Important APIs and Data Structures

- `PartitioningCx` carries `TyCtxt` and the collector `UsageMap`.
- `PlacedMonoItems` returns sorted `CodegenUnit` values plus mono items that may later be internalized.
- `partition()` runs placement, merging, optional internalization, coverage dead-code CGU marking, and final ordering checks.
- `place_mono_items()` assigns root items to CGUs, adds reachable inlined copies, initializes size estimates, and records hidden internalization candidates.
- `merge_codegen_units()` enforces the configured CGU count and merges tiny non-incremental CGUs.
- Visibility helpers include `mono_item_linkage_and_visibility()`, `mono_item_visibility()`, `static_visibility()`, and `default_visibility()`.
- Provider entry points are installed by `provide()`, including `collect_and_partition_mono_items`, `is_codegened_item`, `codegen_unit`, and `size_estimate`.

## Control Flow

Collection starts in `collect_and_partition_mono_items()`, which chooses eager collection when dead code is linked and lazy collection otherwise. It collects mono items and the usage map, runs target-specific graph checks, aborts on earlier errors, and then partitions items in parallel with duplicate symbol checking.

`partition()` first calls `place_mono_items()`. Root `GloballyShared` mono items are placed by characteristic definition path, while `LocalCopy` items are included only as reachable inlined dependencies. Generic functions in incremental builds use a volatile CGU suffix. Each root item receives linkage/visibility and size data, then `UsageMap::for_each_inlined_used_item` recursively discovers inlined dependencies for private CGU-local copies.

After placement, `merge_codegen_units()` repeatedly merges excess CGUs into the smallest of the retained large CGUs, preferring sources with the most duplicated inlined-item overlap. Non-incremental default-CGU builds also merge very small CGUs. Incremental CGUs keep path-derived composite names; non-incremental CGUs are renamed to sorted numeric `-cgu.N` names.

Internalization then marks hidden, single-CGU, non-naked, non-cross-CGU-used candidates as `Internal` linkage. Coverage instrumentation selects a CGU to hold dead-function stubs. Optional debug/stat output prints CGU layouts and per-def monomorphization cost.

## Dependencies

The file depends on `rustc_middle::mono` for `MonoItem`, `CodegenUnit`, `MonoItemData`, and partition output; `rustc_middle::ty` for instances, typing environments, and type characteristic IDs; HIR attributes for linkage and inline attributes; session options for incremental, CGU count, coverage, dead-code linking, and dump formats; collector and graph-check modules from `rustc_monomorphize`; and rustc data structures for deterministic unordered maps/sets.

## Integration Points

This module is the query provider for monomorphization partitioning consumed by later codegen. It integrates with `collector::collect_crate_mono_items`, `target_specific_checks`, self-profiling, `-Zprint-mono-items`, `-Zdump-mono-stats`, coverage instrumentation, share-generics mode, exported symbol computation, and CGU name lookup.

## Risks

Determinism is critical: CGU maps are sorted with stable hashing, names are checked for sorted order, and merge choices are carefully ordered. Visibility errors can either leak private symbols or incorrectly internalize symbols needed by generated entry points, weak lang items, allocator veneers, downstream generic sharing, or naked functions. The inlined-item recursion must avoid missing local copies while not treating non-root `LocalCopy` items as independently placed roots. Size-estimate changes can shift CGU merging and incremental invalidation behavior.

## Test and Build Signals

Relevant signals include successful `collect_and_partition_mono_items` query execution, deterministic CGU names across repeated builds, no `SymbolAlreadyDefined` diagnostics, valid `-Zprint-mono-items` output, valid JSON/Markdown `-Zdump-mono-stats`, coverage builds with one dead-code CGU, and compiler/codegen tests covering incremental CGU partitioning, generic sharing, link-dead-code, exported symbols, and explicit `codegen-units` settings.
