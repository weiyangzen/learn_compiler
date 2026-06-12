# Research: sources/sparse/flowgraph.c

## Purpose
`flowgraph.c` provides graph-ordering and dominance-tree utilities for sparse basic-block CFGs. It computes reverse postorder, immediate dominators, dominator children, dominance levels, and dominance queries.

## Important APIs/Data Structures
- Public APIs are `cfg_postorder()`, `domtree_build()`, and `domtree_dominates()`.
- `struct cfg_info` stores temporary DFS list, generation stamp, and postorder numbering.
- Uses `basic_block` fields `children`, `parents`, `postorder_nr`, `idom`, `doms`, `dom_level`, and `entrypoint.dom_levels`.

## Control Flow
`cfg_postorder()` increments `bb_generation`, recursively labels reachable blocks from the entry block, stores nodes in postorder, then replaces `ep->bbs` with reverse postorder. `domtree_build()` calls that ordering pass, runs the Cooper-Harvey-Kennedy iterative idom algorithm with a temporary `doms[]` array, fills each block's `idom` and `doms`, and assigns levels. `domtree_dominates()` handles reflexive/direct cases, then walks up `b`'s idom chain.

## Dependencies
It depends on `flowgraph.h`, `linearize.h` for CFG structures, `flow.h` for `bb_generation`, and standard `assert`, `stdio`, and `stdlib`.

## Integration Points
Optimizer and analysis passes can call this after CFG cleanup to get stable dominance information. `flow.c` has a separate instruction-level `dominates()` for memory accesses; this file is BB-level dominance.

## Risks
Dominance assumes `ep->bbs` contains only reachable blocks and parent/child lists are consistent. Recursive DFS can be deep on pathological CFGs. `domtree_dominates()` uses level/idom data and becomes stale after CFG mutation unless `domtree_build()` is rerun.

## Test/Build Signals
Tests should cover straight-line, diamond, loop, unreachable-pruned, and multi-parent CFGs. Debug flags `dbg_postorder` and `dbg_domtree` provide textual signals, and assertions validate entry postorder placement and non-null idoms.
