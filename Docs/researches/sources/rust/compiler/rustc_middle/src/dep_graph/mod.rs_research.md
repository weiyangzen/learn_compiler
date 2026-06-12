# Research: sources/rust/compiler/rustc_middle/src/dep_graph/mod.rs

## Purpose

This file is the public facade for the `rustc_middle::dep_graph` module. It wires submodules together, re-exports the main dep graph types, defines the key fingerprint style classification, and adds `TyCtxt` helpers for dependency kind metadata and query forcing.

## Important APIs and Data Structures

- Re-exports: `DepKind`, `DepKindVTable`, `DepNode`, `WorkProductId`, `DepNodeKey`, `DepGraph`, `DepGraphData`, `DepNodeIndex`, `QuerySideEffect`, `TaskDepsRef`, `WorkProduct`, `WorkProductMap`, `RetainedDepGraph`, `SerializedDepGraph`, `SerializedDepNodeIndex`, `DepNodeFilter`, and `EdgeFilter`.
- `KeyFingerprintStyle`: classifies dep node fingerprints as `DefPathHash`, `HirId`, `Unit`, or `Opaque`.
- `KeyFingerprintStyle::is_maybe_recoverable`: reports whether forcing might reconstruct a key.
- `with_deps`: installs a dependency-tracking mode in TLS.
- `read_deps`: reads the current TLS dependency mode if one exists.
- `TyCtxt::dep_kind_vtable`, `TyCtxt::key_fingerprint_style`, and private `TyCtxt::try_force_from_dep_node`.

## Control Flow

Submodules implement the concrete graph behavior, while this file exposes their shared API. Query execution code enters through graph methods, which use `with_deps` to set `ImplicitCtxt.task_deps`. Calls that read query results use `read_deps` to record dependencies.

When red-green evaluation needs to force a previous dep node, `TyCtxt::try_force_from_dep_node` looks up the dep kind's vtable entry and invokes `force_from_dep_node_fn` inside `catch_unwind`. Non-fatal panics print the mark-frame stack before resuming the unwind.

## Dependencies

This file depends on TLS support from `crate::ty`, tracing instrumentation, panic handling, dep graph submodules, `rustc_errors::FatalErrorMarker`, and query-printing helpers.

## Integration Points

The rest of rustc imports dep graph functionality primarily through these re-exports. Query generation fills `DepKindVTable` entries consumed by `TyCtxt::dep_kind_vtable`. The incremental red-green code in `graph.rs` calls back into `try_force_from_dep_node` when previous dependencies need forcing.

## Risks

The facade controls visibility: exporting too much can freeze internal details, while hiding needed types can complicate query integration. `try_force_from_dep_node` must only suppress additional trace output for fatal compiler errors; otherwise panics during forcing would be difficult to diagnose. TLS dependency handling must preserve the previous implicit context except for `task_deps`.

## Test and Build Signals

Build success verifies module wiring and re-exports. Incremental query tests exercise key fingerprint styles and forcing. Panic-path diagnostics can be validated with debug or targeted incremental tests that trigger failed dep node forcing.
