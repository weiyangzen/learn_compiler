# Research: sources/rust/compiler/rustc_mir_transform/src/simplify.rs

## Purpose
`simplify.rs` provides core MIR simplification passes and helpers for CFG cleanup, dead block removal, duplicate switch target cleanup, and local-declaration pruning.

## Important APIs/Data Structures
Main pass enums are `SimplifyCfg` and `SimplifyLocals`. Important helpers include `simplify_cfg`, `CfgSimplifier`, `simplify_duplicate_switch_targets`, `remove_dead_blocks`, `remove_unused_definitions`, `UsedLocals`, `LocalUpdater`, and `UsedInStmtLocals`.

## Control Flow
`simplify_cfg` runs `CfgSimplifier::simplify`, invalidates CFG caches if changed, removes dead blocks, and shrinks block storage. `CfgSimplifier` computes predecessor counts over reachable blocks, strips nops, collapses goto chains, merges single-predecessor goto blocks, and optionally turns all-same-successor switches into gotos when switch reads need not be preserved. `remove_dead_blocks` retains reachable blocks, deduplicates empty unreachable non-cleanup blocks, and remaps successors. `SimplifyLocals` computes actual local uses, repeatedly removes unused definitions/storage markers to a fixed point, builds a compact local map, rewrites all locals, and shrinks declarations.

## Dependencies
The file depends on MIR traversal/visitor APIs, `DenseBitSet`, `IndexVec`, `debuginfo_locals`, `SmallVec`, `itertools::all_equal_value`, and session `mir_preserve_ub` behavior.

## Integration Points
Many passes call `simplify_cfg` after CFG changes. `remove_unused_definitions` is also reused by reference propagation. `SimplifyCfg` variants identify pipeline locations in dumps.

## Risks
This pass can run on built and analysis MIR, so it must preserve UB and nondeterminism before runtime MIR. Switch read removal is guarded for that reason. Local pruning must keep return place, arguments, and debuginfo locals.

## Test/Build Signals
Signals include MIR optimization tests for goto-chain collapse, branch simplification, dead-block compaction, local removal, debuginfo preservation, `-Zmir-preserve-ub`, and validation after phase transitions.
