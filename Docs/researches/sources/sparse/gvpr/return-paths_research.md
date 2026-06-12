# Research: sources/sparse/gvpr/return-paths

## Purpose
`gvpr/return-paths` is a Graphviz `gvpr` post-processing script that rewrites sparse graph output so call sites have explicit return paths. It splits basic-block call sites into call-target nodes, moves outgoing control-flow edges to the end of the split sequence, and adds dotted return edges from callee return nodes back to recorded caller targets.

## Important APIs/Data Structures
- The script operates on Graphviz graph/node/edge objects and attributes produced by `graph.c`.
- `find_owner(obj_t o, graph_t g)` finds the immediate subgraph containing a node or edge endpoint.
- A `calls[]` array acts as a crude hash table keyed by callee subgraph name plus index.
- It relies on node attributes such as `op=ret`, `split`, `line`, `col`, and edge attributes such as `op=br` and `op=call`.

## Control Flow
During `BEG_G`, it sets `$tvtype = TV_en`. For each unsplit call edge, it clears the edge label, creates one or more split target nodes in the caller's owner subgraph, records each target in `calls[]`, connects split nodes with dotted call edges, replaces transformed call edges where needed, and moves outgoing branch edges from the original tail to the last split node. For every node with `op == "ret"`, it scans subgraphs containing that return and adds dotted `op=ret` edges to recorded caller target nodes. `END_G` writes the transformed graph.

## Dependencies
It depends on the `gvpr` tool and on DOT files with sparse-specific attributes from `graph.c`. It is not compiled by the C build.

## Integration Points
Typical pipeline is `graph ... | return-paths`, optionally followed by `subg-fwd` or `subg-rev`, then Graphviz layout tools. The forward/reverse partition scripts expect the explicit return edges this script creates when interprocedural call/return paths matter.

## Risks
The script is tightly coupled to exact DOT attribute names emitted by `graph.c`; changes to labels, node IDs, subgraph attributes, or `op` values can silently produce empty or misleading output. Split node names are synthesized from the tail node name plus an offset, so collisions are possible if naming conventions change.

## Test/Build Signals
Run `gvpr -f sources/sparse/gvpr/return-paths` on graph output containing functions with explicit returns, fallthrough returns, and no-return paths. Expected signal is a valid DOT output containing only return-related paths.
