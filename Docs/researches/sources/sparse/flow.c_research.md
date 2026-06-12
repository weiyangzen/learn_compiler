# Research: sources/sparse/flow.c

## Purpose
`flow.c` performs control-flow graph cleanup and low-level IR maintenance. It removes phi sources for deleted edges, simplifies branches, rewrites or merges basic blocks, removes unreachable blocks, checks memory access bounds, evaluates simple memory-operation dominance, and kills dead stores.

## Important APIs/Data Structures
- Public APIs include `remove_phisources()`, `simplify_flow()`, `convert_instruction_target()`, `dominates()`, `kill_dead_stores()`, `check_access()`, `kill_bb()`, `kill_unreachable_bbs()`, `vrfy_flow()`, `convert_to_jump()`, `simplify_cfg_early()`, and `pack_basic_blocks()`.
- `bb_generation` is a global traversal stamp for reachability and recursive walks.
- Uses `struct entrypoint`, `struct basic_block`, `struct instruction`, phi pseudo lists, parent/child BB lists, and pseudo use lists from `linearize.h`.
- Repeat flags `REPEAT_CSE` and `REPEAT_CFG_CLEANUP` coordinate additional optimization passes.

## Control Flow
Branch simplification starts at `simplify_flow()` and scans conditional branch terminators. It can simplify phi-fed branches or branches-to-branches by retargeting edges through `rewrite_branch()`. CFG cleanup functions remove unreachable BBs, convert constant branches/switches to jumps, retarget parents away from forwarder blocks, and merge single-parent/single-child blocks. Memory cleanup walks blocks backward to kill stores that cannot be observed and uses `dominates()` to reason about load/store aliasing and overlap.

## Dependencies
This file depends on parser/expression types, IR structures and pseudo-user APIs, `simplify.h` helpers such as `kill_insn()` and replacement utilities, `target.h` byte/bit conversion, and diagnostic/assert infrastructure.

## Integration Points
`linearize.c` creates the CFG and basic IR structures that this file mutates. `memops.c` uses `dominates()`, `kill_dead_stores()`, and instruction killing. Optimizer pass orchestration uses the repeat flags set here. `flowgraph.c` and `ir.c` assume parent/child and phi invariants preserved by this code.

## Risks
- Phi-source order must match parent order; edge deletion only removes one phi source for one edge, which matters for duplicate switch/branch edges.
- Retargeting parent/child lists while iterating can invalidate iterators; the file uses first-element loops in several places for that reason.
- Alias reasoning in `dominates()` is intentionally conservative and can return unknown; making it aggressive risks invalid load/store elimination.
- Block merging must repair phi nodes and phisource instructions or SSA use lists become inconsistent.

## Test/Build Signals
Signals include CFG simplification tests for constant branches, branch-to-branch chains, switch edge cleanup, unreachable blocks, and single-edge block merging; SSA/phi validation via `ir_validate()`; memory tests for volatile/nonlocal/static stores and invalid bounds warnings; and optimizer rerun behavior through `repeat_phase`.
