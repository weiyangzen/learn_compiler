# Research: sources/sparse/flow.h

## Purpose
`flow.h` declares CFG and flow-simplification services used by sparse optimization and memory-operation passes.

## Important APIs/Data Structures
- Exposes `bb_generation` traversal stamping.
- Defines repeat flags `REPEAT_CSE` and `REPEAT_CFG_CLEANUP`.
- Declares CFG mutation APIs (`remove_phisources()`, `simplify_flow()`, `pack_basic_blocks()`, `simplify_cfg_early()`, `convert_to_jump()`, `kill_bb()`, `kill_unreachable_bbs()`).
- Declares pseudo/instruction maintenance APIs (`convert_instruction_target()`, `remove_dead_insns()`, `kill_insn()`, `kill_use()`, `remove_use()`).
- Provides inline wrappers `kill_instruction()` and `kill_instruction_force()`.

## Control Flow
The header has only inline wrappers. Runtime behavior is implemented mostly in `flow.c`, with some declarations implemented in optimization/simplification files outside this work item.

## Dependencies
It includes `lib.h` for `pseudo_t` and list declarations, and forward-declares `struct entrypoint` and `struct instruction`.

## Integration Points
`linearize.c`, `flowgraph.c`, `liveness.c`, `memops.c`, and optimizer code include this header to mutate IR and schedule repeated optimization. The inline kill wrappers normalize force and non-force deletion calls.

## Risks
Because this header advertises mutation primitives, callers can easily break use-list or CFG invariants if they bypass the expected helper sequence. Repeat-flag bit values are part of optimizer coordination and should remain stable unless all pass scheduling is updated.

## Test/Build Signals
Compile all flow consumers after signature changes. Behavioral checks should include deleted-instruction use lists, forced versus normal kills, CFG cleanup repeat scheduling, and pseudo-list lookup behavior.
