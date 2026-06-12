# Research: sources/sparse/dominate.c

## Purpose

`dominate.c` computes iterated dominance frontiers for Sparse basic blocks. The comments cite Sreedhar and Gao's linear-time phi-node placement algorithm, and the implementation is intended for SSA-related flow analysis.

## Important APIs/Data Structures

- Public API: `idf_compute(struct entrypoint *ep, struct basic_block_list **idf, struct basic_block_list *alpha)`.
- Debug API: `idf_dump(struct entrypoint *ep)`.
- `struct piggy` is a per-dominance-level work bank containing lists of basic blocks.
- Generation flag bits: `VISITED`, `INPHI`, and `ALPHA` are packed into `bb->generation`.

## Control Flow

`idf_compute()` initializes a level-indexed bank sized by `ep->dom_levels`, resets generation markers on every block, marks the input `alpha` blocks, and repeatedly pops the deepest available block. `visit()` adds qualifying join-edge children to the IDF, pushes unmarked non-alpha nodes back into the bank, and recursively visits dominance-tree children. `idf_dump()` builds the dominator tree, computes the IDF of each block as a singleton alpha set, and prints the results.

## Dependencies

The file includes `dominate.h`, `flowgraph.h`, `linearize.h`, `flow.h`, `assert.h`, `stdlib.h`, and `stdio.h`. It depends on `struct entrypoint`, `struct basic_block`, block fields such as `children`, `doms`, `idom`, `dom_level`, `generation`, and global `bb_generation`.

## Integration Points

This pass integrates with dominator tree construction and SSA phi placement. Callers provide an alpha set of definition blocks and receive an IDF list that can be used for phi insertion. The debug function integrates with label rendering through `show_label()` and function naming through `show_ident()`.

## Risks

The implementation stores temporary flags in `bb->generation` and has a FIXME noting that sparse sets would be cleaner. It assumes valid `ep->dom_levels`, dominator relationships, and initialized CFG children/doms. `bank_init()` does not check allocation failure. Incorrect generation arithmetic could conflict with other passes that use `bb->generation`.

## Test/Build Signals

Tests should build CFGs with straight-line blocks, diamonds, loops, and multiple-definition alpha sets, then compare IDF output to expected join blocks. A useful debug signal is `idf_dump()` output after `domtree_build(ep)`.
