# Research: sources/rust/compiler/rustc_incremental/src/persist/clean.rs

## Purpose

`persist/clean.rs` implements internal test support for `#[rustc_clean]` attributes. It validates, after loading incremental state, whether selected dependency graph nodes are clean, dirty, or actually loaded from disk for a given revision configuration.

This complements `assert_dep_graph.rs`: `clean.rs` checks the initial state of the dependency graph after cache loading, while `assert_dep_graph.rs` checks final graph reachability after codegen.

## Important APIs/data structures

- `check_clean_annotations(tcx)` is the entry point.
- Label arrays such as `BASE_CONST`, `BASE_FN`, `BASE_HIR`, `BASE_IMPL`, `BASE_MIR`, `BASE_STRUCT`, and combined `LABELS_*` constants define automatic dep-node expectations by HIR item kind.
- `Labels` is an unordered set of strings.
- `Assertion` stores three label sets: `clean`, `dirty`, and `loaded_from_disk`.
- `CleanVisitor` converts active `RustcCleanAttribute` values into assertions and checks each item.
- `FindAllAttrs` walks all HIR attributes to report active `#[rustc_clean]` attributes that were not checked.

## Control flow

`check_clean_annotations` returns unless `-Z query-dep-graph` and `rustc_attrs` are enabled. It then runs under `tcx.dep_graph.with_ignore`, walks all free items, trait items, impl items, and foreign items, and calls `CleanVisitor::check_item` for each.

For every active `#[rustc_clean]` attribute on an item, `assertion_maybe` checks whether the attribute's `cfg` is active. `assertion_auto` obtains automatic labels for the item kind, removes `except` labels from the clean set, and records `except` as dirty labels. `loaded_from_disk` labels are checked independently.

`check_item` converts labels to dep nodes using the item's def-path hash. Clean nodes call `dep_graph.is_red` and emit `NotClean` if red. Dirty nodes call `dep_graph.is_green` and emit `NotDirty` if green. Loaded-from-disk checks use either an exact `DepNode` or a dep kind fallback for opaque/unit hashes.

Finally, `FindAllAttrs` reports `UncheckedClean` for active attributes that were discovered by the full attribute walk but not processed as an item check.

## Dependencies

The module depends on HIR node and attribute types, `TyCtxt`, dep node label conversion, dep graph color/debug APIs, unordered and hash sets, and diagnostics from `crate::errors`.

## Integration points

`persist::load::setup_dep_graph` calls `clean::check_clean_annotations(tcx)` as part of dependency graph setup after previous graph state is available. The attributes are internal rustc test features and require `rustc_attrs`.

The label lists mirror expected query dependencies for constants, functions, HIR-only items, impls, traits, ADTs, and associated items. Any change to query names or dependency behavior may require updating these lists and UI tests.

## Risks

The automatic label mapping is intentionally incomplete for some HIR kinds and emits fatal diagnostics for unsupported items. Incorrect label sets can make tests assert the wrong incremental behavior. The `except` handling is strict: specifying a label not present in the automatic set is fatal.

Loaded-from-disk assertions are particularly sensitive because a query can be green without deserializing its result. This file distinguishes those cases to prevent weak tests.

## Test/build signals

The main signals are UI tests using `#[rustc_clean]`, `except=`, and `loaded_from_disk=` across revision cfgs. Failures appear as `NotClean`, `NotDirty`, `NotLoaded`, `AssertionAuto`, or `UncheckedClean` diagnostics. Build success also depends on label constants matching names exposed by `rustc_middle::dep_graph::label_strs`.
