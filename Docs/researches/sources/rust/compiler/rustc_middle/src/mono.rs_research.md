# Research: sources/rust/compiler/rustc_middle/src/mono.rs

## Purpose

This file defines shared monomorphization and codegen-unit metadata used by rustc middle/codegen layers. It models monomorphized items, decides whether each item should be emitted as a globally shared symbol or local per-codegen-unit copy, stores codegen-unit item maps and size estimates, builds stable codegen-unit names, and classifies collection mode for used versus mentioned items.

## Important APIs and Data Structures

- `InstantiationMode` distinguishes `GloballyShared { may_conflict }` from `LocalCopy`.
- `NormalizationErrorInMono` is a marker error type for monomorphization normalization failures.
- `MonoItem<'tcx>` represents a codegen-able unit: `Fn(Instance<'tcx>)`, `Static(DefId)`, or `GlobalAsm(ItemId)`.
- `MonoItem` methods expose user-defined classification, size estimate, generic-function detection, symbol name, instantiation mode, explicit linkage, instantiability, local span, dep-node construction, crate number, and `DefId`.
- `opt_incr_drop_glue_mode` is a helper for optimized incremental builds that tunes drop-glue instantiation based on ADT shape, destructors, enum status, and cross-crate inlinability.
- `MonoItemPartitions<'tcx>` stores all codegen units and all mono item definition IDs.
- `CodegenUnit<'tcx>` stores a stable name, `FxIndexMap<MonoItem<'tcx>, MonoItemData>`, size estimate, primary flag, and dead-code-coverage flag.
- `MonoItemData` caches inlining/local-copy choice, linkage, visibility, and size estimate.
- `Visibility` models default, hidden, and protected dynamic symbol visibility and converts from target `SymbolVisibility`.
- `CodegenUnitNameBuilder<'tcx>` builds stable, filesystem-safe CGU names with optional mangling/shortening.
- `CollectionMode` distinguishes optimization-dependent `UsedItems` from optimization-independent `MentionedItems`.

## Control Flow

`MonoItem::instantiation_mode` is the main decision tree. It first forces statics, global asm, entrypoints, extern-indicator functions, and naked functions into globally shared emission. It special-cases drop glue based on optimization and incremental settings, delegating optimized incremental cases to `opt_incr_drop_glue_mode`. It then keeps non-cross-crate-inlinable and non-required-inline functions globally shared, handles `-Clink-dead-code`, forces `#[inline(always)]` to local copies, keeps generic `#[inline(never)]` functions globally shared, and finally uses optimization level as the fallback: optimized builds use `LocalCopy`, unoptimized builds use globally shared emission with conflict prevention.

`MonoItem::is_instantiable` maps the item to `(def_id, args)` and asks `TyCtxt` whether instantiated predicates are impossible; global asm is always instantiable. `CodegenUnit::items_in_deterministic_order` collects item/data pairs and sorts either by symbol name or by source span plus symbol name when source-order codegen is requested.

`CodegenUnitNameBuilder::build_cgu_name` constructs an unmangled name from crate name, stable crate ID, local-crate suffix for upstream crates, components, and optional special suffix, then either shortens the human-readable name or hashes it depending on session options.

## Dependencies

The file depends on standard formatting, hashing, and `Cow`; rustc data structures for base-N mangling, fingerprints, stable hashing, `FxIndexMap`, and `UnordMap`; HIR item IDs and codegen attributes; `DefId`, `CrateNum`, `DefIdSet`, and `LOCAL_CRATE`; session optimization settings; spans and symbols; target symbol visibility; and tracing.

It integrates with dependency graph constructors `make_compile_codegen_unit` and `make_compile_mono_item`, dep-graph `WorkProduct` types, codegen function attribute flags, and type-context structures such as `Instance`, `InstanceKind`, `GenericArgs`, `Ty`, `SymbolName`, and `TyCtxt`.

## Integration Points

Codegen partitioning uses `MonoItem`, `MonoItemData`, `MonoItemPartitions`, and `CodegenUnit` to decide what gets emitted where. Incremental compilation uses stable hash keys, codegen-unit names, work product IDs, and previous work products. Symbol naming integrates with `TyCtxt::symbol_name`, explicit linkage attributes, visibility, and target object-file rules. Collection mode integrates with monomorphization collection by separating actually used items from optimization-independent mentioned items.

MIR/codegen integration appears through `Instance`-based functions, size estimates, predicate instantiability checks, drop glue handling, and codegen dep nodes consumed by backends including rustc_codegen_cranelift.

## Risks

- Instantiation-mode heuristics balance code size, optimization, incremental compilation, linkage correctness, and symbol conflicts; small changes can affect compile times or duplicate/missing symbols.
- `opt_incr_drop_glue_mode` has comments noting inherited heuristics and possible room for better checks, especially around enum drop glue.
- Exported symbols must not accidentally become `LocalCopy`; the decision tree relies on consistency with cross-crate inlinability and required-inline decisions.
- CGU names must remain stable and collision-resistant across crates and sessions; mistakes can break incremental cache lookup or object file naming.
- `CodegenUnit::size_estimate` asserts that `compute_size_estimate` has been called for non-empty units.
- Deterministic ordering depends on stable symbol names and, under source-order mode, usable local spans not from macros.

## Test and Build Signals

No tests are defined in this file. Build signals include stable hashing implementations, encoding/decoding derives, and exhaustive matches over `MonoItem` and `InstanceKind`. Functional validation is indirect through codegen tests, incremental compilation tests, symbol/linkage tests, coverage/dead-code tests, and backend tests that consume `codegen_dep_node`, CGU work products, and deterministic item ordering.
