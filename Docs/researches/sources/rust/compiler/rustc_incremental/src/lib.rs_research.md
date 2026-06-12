# Research: sources/rust/compiler/rustc_incremental/src/lib.rs

## Purpose

`lib.rs` is the root of the `rustc_incremental` crate. It documents the crate as support for serializing and reloading the dependency graph, declares the crate modules, re-exports selected persistence APIs, and installs compiler providers for incremental hooks.

## Important APIs/data structures

- Module declarations: `assert_dep_graph`, `errors`, and `persist`.
- Public re-exports from `persist`: `copy_cgu_workproduct_to_incr_comp_cache_dir`, `finalize_session_directory`, `in_incr_comp_dir`, `in_incr_comp_dir_sess`, `load_query_result_cache`, `save_work_product_index`, and `setup_dep_graph`.
- `provide(providers: &mut Providers)` registers crate hooks with the compiler provider table.

The crate uses `#![deny(missing_docs)]`, so exposed public items need documentation, and enables the `file_buffered` feature used by file I/O in this crate.

## Control flow

Compilation enters this crate through consumers that call the re-exported APIs or through the provider hook table. `provide` assigns `providers.hooks.assert_dep_graph` to `assert_dep_graph::assert_dep_graph` and assigns `providers.hooks.save_dep_graph` to a closure that times and invokes `persist::save_dep_graph(tcx)`.

No incremental state is managed directly in this file. It delegates all behavior to `persist` and `assert_dep_graph`.

## Dependencies

`lib.rs` depends on `rustc_middle::util::Providers` for hook registration. The modules it declares depend on the rest of rustc internals, but the root keeps its direct dependency surface small.

## Integration points

This file is the public boundary for the crate. Other rustc components import the re-exported persistence functions from `rustc_incremental` rather than reaching into `persist` internals. The provider hook registration integrates graph assertion and graph saving into the compiler query/session flow.

The timing label `serialize_dep_graph` gives profiling integration for dep graph saving.

## Risks

Changing re-exports can break downstream compiler crates that depend on this public crate surface. Changing provider hooks can silently disable debug assertions or dep graph persistence. The missing-docs denial means new public exports must include docs or the crate will fail to compile.

## Test/build signals

Build success verifies module wiring and public re-exports. Runtime signals include the `serialize_dep_graph` timer appearing when dep graph saving runs, and `assert_dep_graph` behavior being available through provider hooks when unstable dep graph options are enabled.
