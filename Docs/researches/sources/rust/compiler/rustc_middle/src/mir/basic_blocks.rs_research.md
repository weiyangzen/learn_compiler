# Research: sources/rust/compiler/rustc_middle/src/mir/basic_blocks.rs

## Purpose
This file wraps MIR basic block storage with lazily computed control-flow graph caches for predecessors, reverse postorder, and dominators.

## Important APIs/Data Structures
`BasicBlocks<'tcx>` stores an `IndexVec<BasicBlock, BasicBlockData<'tcx>>` plus an `Arc<Cache>`. `Cache` contains `OnceLock` values for predecessors, reverse postorder, and dominators. `Predecessors` is an `IndexVec<BasicBlock, SmallVec<[BasicBlock; 4]>>`. Public methods include `new`, `dominators`, `predecessors`, `reverse_postorder`, `as_mut`, `as_mut_preserves_cfg`, and `invalidate_cfg_cache`.

## Control Flow
Lazy getters compute data on first use. `predecessors` initializes an empty predecessor vector and pushes each source block into each successor's list. `reverse_postorder` runs MIR `Postorder` from `START_BLOCK` and reverses the result. `dominators` delegates to graph dominator computation. `as_mut` invalidates the CFG cache before returning mutable block storage, while `as_mut_preserves_cfg` relies on the caller's promise not to alter successors. `invalidate_cfg_cache` clears in place if the cache arc is unique, otherwise replaces the arc.

## Dependencies
The file depends on rustc graph traits and dominator algorithms, `IndexVec`, `SmallVec`, MIR traversal, `BasicBlockData`, `START_BLOCK`, serialization traits, stable hashing, and the trivial traversal macro.

## Integration Points
MIR analyses and optimization passes use `BasicBlocks` as the graph implementation via `DirectedGraph`, `StartNode`, `Successors`, and `Predecessors`. Borrow checking clones MIR bodies and benefits from shared `Arc<Cache>`.

## Risks
Calling `as_mut_preserves_cfg` and then changing CFG edges leaves stale caches. Cache encoding, decoding, stable hashing, and type traversal intentionally ignore cache contents, so correctness relies on recomputation. Unreachable blocks may not appear in reverse postorder from `START_BLOCK`.

## Test/Build Signals
MIR pass tests that mutate CFGs, compute dominators, and inspect predecessors validate cache invalidation. Serialization/stable-hash implementations compile only if private cache handling remains coherent. Debugging stale caches requires checking uses of `as_mut_preserves_cfg`.
