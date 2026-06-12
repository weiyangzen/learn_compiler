# Research: sources/sparse/memops.c

## Purpose
`memops.c` simplifies memory operations in sparse IR. It eliminates redundant loads, converts loads into phis when dominated by different predecessor values, kills dominated stores, and invokes dead-store elimination for safe local symbols.

## Important APIs/Data Structures
- Public API: `simplify_memops(struct entrypoint *ep)`.
- Key helpers are `simplify_loads()`, `find_dominating_parents()`, `rewrite_load_instruction()`, `kill_dominated_stores()`, `try_to_kill_store()`, `local_pseudo()`, and `compatible_loads()`.
- Uses `OP_LOAD`, `OP_STORE`, `OP_PHI`, `OP_PHISOURCE`, pseudo user lists, BB parents, `entrypoint.accesses`, and flow helpers.

## Control Flow
`simplify_memops()` first walks BBs in reverse order to simplify loads, then walks again to kill stores dominated by later stores, then iterates symbol-address pseudos and calls `kill_dead_stores()` for eligible nonvolatile, nonstatic, nonnonlocal symbols. Load simplification searches backward in the same block, then recursively through parents using `find_dominating_parents()`; if all parents agree it replaces the load with an existing pseudo, otherwise it rewrites the load into a phi.

## Dependencies
It depends on `linearize.h`, `simplify.h`, and `flow.h` for IR mutations, dominance checks, pseudo replacement, and instruction killing. Type helpers identify integral versus float compatibility and symbol locality.

## Integration Points
This is part of the optimizer's memory cleanup pipeline. It relies on `flow.c` for `dominates()` and dead-store recursion, and it sets `repeat_phase` flags to trigger CSE after changes.

## Risks
- Alias analysis is intentionally conservative; incorrect locality or alias decisions can remove necessary loads/stores.
- Phi-source cleanup after failed parent dominance search must restore repeat flags and kill temporary phisources.
- Load replacement must respect volatile memory and incompatible integer/float load types.
- Address-taken detection depends on pseudo users being accurate.

## Test/Build Signals
Tests should include redundant loads, stores overwritten before loads, volatile loads/stores, local versus nonlocal/static symbols, address-taken locals, parent-merged load phis, incompatible float/integer loads, and alias-unknown accesses. IR dumps should show removed `OP_LOAD`/`OP_STORE` and introduced `OP_PHI` only where safe.
