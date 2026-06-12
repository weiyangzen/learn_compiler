# Research: sources/rust/src/bootstrap/src/utils/step_graph.rs

## Purpose
`step_graph.rs` records bootstrap step execution relationships and writes Graphviz DOT files for visualization when tracing support is enabled.

## Important APIs and Data Structures
`StepGraph` stores one `DotGraph` per dry-run mode key. `register_step_execution` records a step node and an optional parent edge. `register_cached_step` records a dashed cached edge between an existing parent and step. `store_to_dot_files` writes every graph to `step-graph.dot` or `step-graph.dryrun.dot`.

`DotGraph` stores `nodes`, unique `edges`, and a `key_to_index` map. `Node` stores a display label and tooltip. `NodeHandle` wraps node indexes. `Edge` stores source, destination, and cached/uncached style.

## Control Flow
When a step executes, `register_step_execution` selects the dry-run or real graph, renders the step debug output as a stable key, derives a label from step metadata or pretty type name, adds a node, and adds a solid edge from an existing parent if present. Cached step registration looks up existing parent and child nodes and adds a dashed edge only if no solid edge already exists. Rendering writes DOT syntax: graph header, escaped node labels/tooltips, sorted edges with solid or dashed style, and graph footer.

## Dependencies
The module depends on `Step`, `AnyDebug`, `pretty_step_name`, the `t!` helper, standard collections, `Debug`, `BufWriter`, and filesystem output. It is feature-gated by `utils/mod.rs` under `tracing`.

## Integration Points
`Build` conditionally owns a `StepGraph`, and `Build::report_step_graph` persists it. Builder step execution hooks can call the registration methods to capture dependency relationships for real and dry-run execution.

## Risks
Node identity is based on debug rendering, so unstable or non-unique debug output can merge or duplicate graph nodes incorrectly. `DotGraph::add_node` always appends and overwrites the key mapping, so repeated execution keys may point to the latest node. Cached edges are only recorded if both nodes already exist. DOT escaping only handles double quotes, not every possible Graphviz-sensitive character.

## Test and Build Signals
No listed tests target this file. Build signals are generated `.dot` files in the requested output directory, solid edges for first executions, dashed edges for cache hits, and separate dry-run graph files.
