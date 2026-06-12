# Research: sources/rust/compiler/rustc_monomorphize/src/collector.rs

## Purpose
This file builds the mono item graph for the current crate. It discovers root mono items from HIR, recursively scans monomorphic MIR to find used items, evaluates constants early, tracks mentioned items that may be optimized away, and returns the deterministic set of `MonoItem`s plus a usage graph.

## Important APIs and Data Structures
`MonoItemCollectionStrategy` selects eager or lazy collection. `SharedState` holds concurrent visited, mentioned, and usage-map sets. `UsageMap` records used items per user and reverse users for diagnostics and graph checks. `MonoItems` is an insertion-ordered map from `MonoItem` to first span.

Core functions include `collect_crate_mono_items`, `collect_roots`, `collect_items_root`, `collect_items_rec`, `collect_items_of_instance`, `items_of_instance`, `visit_fn_use`, `visit_instance_use`, `visit_drop_use`, `collect_alloc`, `collect_const_value`, `visit_mentioned_item`, `should_codegen_locally`, and `provide`.

`MirUsedCollector` is the MIR visitor that finds function references, calls, drops, unsizing casts, thread-local references, inline asm symbols, assert panic functions, unwind terminate helpers, and constants.

## Control Flow
Collection starts in `collect_crate_mono_items`. It gathers roots through `collect_roots`, initializes shared state, and parallel-walks each root with `collect_items_root`. After recursion, it sorts the visited set using stable hashing for deterministic output.

`collect_roots` walks free items, impl items, and nested bodies. Lazy mode roots include entry/reachable/non-generic symbols and selected externally implementable/internal symbols. Eager mode also includes non-generic functions, drop glue for monomorphic ADTs, constants, default impl methods, and selected closures/coroutines.

`collect_items_rec` handles each mono item kind. Statics evaluate initializers and collect referenced allocations. Functions query `items_of_instance`, run recursion-limit checks, record usage, recurse into used items, then process mentioned items. Global asm scans symbol operands. It also emits contextual notes if post-monomorphization errors appear during collection.

`collect_items_of_instance` obtains monomorphic MIR, checks normalization, runs mono-time checks, visits mono-reachable blocks for used items, evaluates required consts, and walks `body.mentioned_items()` for const-eval consistency.

## Dependencies
The file depends on HIR root APIs, MIR traversal and visitors, mono item types, `Instance` resolution, const-eval/global allocation APIs, target/session options, parallel data structures, stable hashing, diagnostics from `errors.rs`, and provider registration. It calls into `crate::custom_coerce_unsize_info` and `crate::util`.

## Integration Points
`provide` installs `should_codegen_locally` and `items_of_instance` query providers. `mono_checks::check_mono_item` is triggered for each collected instance. `UsageMap` feeds graph-level checks such as static-initializer cycle detection. The collector must stay synchronized with MIR mentioned-item gathering in `rustc_mir_transform`.

## Risks
Collection order is parallel and must be stabilized before output. Used-item and mentioned-item logic must remain in sync or optimized-away code may hide const-eval failures. `should_codegen_locally` is central to cross-crate codegen correctness and can over- or under-collect. Recursive generic instantiation must be bounded. Constant evaluation during collection can produce diagnostics, so spans and usage maps matter for user-facing errors.

## Test and Build Signals
Signals include compiler bootstrap, monomorphization tests for eager/lazy modes, incremental compilation stability, const-eval error tests in optimized-away code, cross-crate inline tests, vtable/unsizing codegen tests, recursion-limit UI tests, and graph-check consumers of `UsageMap`. Deterministic mono item ordering is important for reproducible builds.
