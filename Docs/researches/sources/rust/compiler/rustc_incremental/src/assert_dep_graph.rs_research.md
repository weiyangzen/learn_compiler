# Research: sources/rust/compiler/rustc_incremental/src/assert_dep_graph.rs

## Purpose

`assert_dep_graph.rs` is debugging and test support for dependency graph construction. It can dump the retained dependency graph to `.txt` and Graphviz `.dot` files, and it checks internal rustc attributes that assert reachability relationships between dep graph nodes after code generation.

The assertions are intended for UI tests and debugging. `#[rustc_if_this_changed]` marks source dep nodes, while `#[rustc_then_this_would_need]` marks target dep nodes that should be reachable as dependents.

## Important APIs/data structures

- `assert_dep_graph(tcx)` is the entry point. It runs under `tcx.dep_graph.with_ignore` to avoid contaminating the graph with assertion queries.
- `Sources` stores `(Span, DefId, DepNode)` tuples for `rustc_if_this_changed`.
- `Targets` stores `(Span, Symbol, HirId, DepNode)` tuples for `rustc_then_this_would_need`.
- `IfThisChanged` is a HIR visitor that extracts parsed attributes from items, trait items, impl items, fields, and crate root.
- `GraphvizDepGraph` adapts a filtered dep graph to `rustc_graphviz`'s `GraphWalk` and `Labeller` traits.
- Filtering helpers include `node_set`, `filter_nodes`, `walk_nodes`, `walk_between`, and `filter_edges`.

## Control flow

`assert_dep_graph` first optionally dumps the retained graph if `-Z dump-dep-graph` is set. If `-Z query-dep-graph` is absent, or `rustc_attrs` is disabled, it exits without walking HIR.

When enabled, it creates an `IfThisChanged` visitor, processes crate-level attrs, walks item-like HIR, and collects source/target dep nodes. Attribute labels are converted with `DepNode::from_label_string`, defaulting `rustc_if_this_changed` to `opt_hir_owner_nodes` when no label is supplied. Unknown labels emit fatal diagnostics.

`check_paths` handles validation. If there are targets but no sources, it emits `MissingIfThisChanged`. Otherwise it obtains the retained dep graph, computes transitive predecessors of each source node, and emits either `Ok` or `NoPath` diagnostics for every target.

Graph dumping writes `${RUST_DEP_GRAPH:-dep_graph}.txt` with edge lines and `${path}.dot` with Graphviz output. `RUST_DEP_GRAPH_FILTER` can select source, target, or source-to-target subgraphs.

## Dependencies

The module depends on HIR attributes and visitors, `TyCtxt`, retained dep graph APIs, dep node label conversion, graph traversal structures from `rustc_data_structures`, Graphviz rendering, filesystem I/O, environment variables, tracing, and diagnostics from `crate::errors`.

## Integration points

`lib.rs::provide` installs `assert_dep_graph::assert_dep_graph` as the `providers.hooks.assert_dep_graph` hook. It is therefore invoked by the compiler's hook mechanism after codegen when requested by unstable options.

The file shares test intent with `persist::clean`: this file checks the final retained graph, while `persist::clean` checks initial clean/dirty state after loading from disk.

## Risks

The code intentionally emits errors for both success and failure so UI tests can match output. That makes wording and span placement part of the test contract. Reachability direction is subtle: it uses `transitive_predecessors(source_dep_node)` and tests whether target nodes are dependents according to retained graph semantics.

Graph filters are debug-only but can panic on invalid filter syntax via `bug!`. Dumping assumes file creation and writes succeed through `unwrap`, acceptable for debug tooling but not robust user-facing behavior.

## Test/build signals

Signals include UI tests using `#[rustc_if_this_changed]` and `#[rustc_then_this_would_need]`, `-Z query-dep-graph` behavior, successful `.txt` and `.dot` output under `-Z dump-dep-graph`, and diagnostics from `errors::{Ok, NoPath, MissingIfThisChanged, UnrecognizedDepNode}`.
