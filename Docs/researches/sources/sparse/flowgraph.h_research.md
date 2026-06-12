# Research: sources/sparse/flowgraph.h

## Purpose
`flowgraph.h` declares utilities for CFG reverse postorder and dominance-tree analysis.

## Important APIs/Data Structures
- `cfg_postorder(struct entrypoint *ep)` assigns reverse-postorder links and per-BB order numbers.
- `domtree_build(struct entrypoint *ep)` fills `idom`, `doms`, `dom_level`, and `entrypoint.dom_levels`.
- `domtree_dominates(struct basic_block *a, struct basic_block *b)` answers BB dominance queries.

## Control Flow
The header contains declarations and documentation comments only. Implementations live in `flowgraph.c`.

## Dependencies
It includes `<stdbool.h>` and forward-declares `struct entrypoint` and `struct basic_block`.

## Integration Points
CFG analysis/optimization passes include this header when they need traversal order or dominance information. It relies on the `linearize.h` basic-block layout without including that header directly.

## Risks
Consumers must treat dominance data as invalid after CFG mutations. Calls require a valid entry block and connected parent/child lists.

## Test/Build Signals
Compile signal is successful inclusion by analysis passes. Runtime signal is correct idom/dom-level data after `domtree_build()` and stable boolean answers from `domtree_dominates()` on known CFG shapes.
