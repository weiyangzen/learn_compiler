# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/view_crate_graph.rs

## Purpose
This module renders the currently loaded rust-analyzer crate graph into Graphviz DOT text for IDE visualization. It can show either the full graph or only workspace crates.

## Important APIs and Data Structures
The main API is `view_crate_graph(db, full) -> String`. `DotCrateGraph` stores the crates selected for rendering as an `FxHashMap<Crate, (&BuiltCrateData, &ExtraCrateData)>`. The `Edge` alias models dependency edges as `(source_crate, BuiltDependency)`. Implementations of `dot::GraphWalk` and `dot::Labeller` define nodes, edges, node ids, labels, and shape.

## Control Flow
The function collects all crates from the database, attaches crate data and extra data, filters out library roots unless `full` is true, constructs `DotCrateGraph`, renders it with `dot::render`, and returns UTF-8 DOT output. Edge enumeration walks each retained crate's dependencies and keeps only dependencies whose targets are also retained.

## Dependencies
The code depends on `ide_db::base_db` crate metadata, source roots, Salsa ids through `AsId`, `FxHashMap`, and the external `dot` crate. Workspace filtering uses `SourceDatabase` APIs to map crate root files to source roots and exclude library roots.

## Integration Points
Editor actions use the DOT output as input for Graphviz rendering. Node labels come from crate display names, with `(unnamed crate)` as a fallback. The `full` flag is the integration knob for including sysroot/crates.io-style library crates.

## Risks
DOT node ids are derived from Salsa indices and are stable only within a database instance. Workspace filtering depends on source-root classification; incorrectly classified roots alter graph visibility. The function unwraps DOT rendering and UTF-8 conversion, relying on controlled generated content.

## Test/Build Signals
There are no local tests. Build signals come from the `dot` trait implementations and database API compatibility. Manual validation requires loading a workspace and checking that generated DOT includes expected local crates and edges.
