# Research: sources/llvm-project/mlir/lib/Analysis/Liveness.cpp

## Purpose
This file implements MLIR block-level liveness analysis. Given an operation, it computes live-in and live-out `Value` sets for all blocks nested under that operation, resolves per-value live intervals across blocks, answers whether a value is dead after an operation, and prints analysis results in a deterministic diagnostic format.

## Important APIs/data structures
- `BlockInfoBuilder` is the construction-time record for a block, holding `inValues`, `outValues`, `defValues`, and `useValues`.
- `Liveness` owns the analyzed root operation and a `blockMapping` from `Block *` to `LivenessBlockInfo`.
- `Liveness::resolveLiveness` returns the operations covered by a value's live range.
- `Liveness::getLiveIn`, `getLiveOut`, `getLiveness`, and `isDeadAfter` are the primary query methods.
- `LivenessBlockInfo` provides per-block helpers: `isLiveIn`, `isLiveOut`, `getStartOperation`, `getEndOperation`, and `currentlyLiveValues`.

## Control Flow
Construction calls `Liveness::build`, which invokes `buildBlockMapping`. Each block is first initialized by `BlockInfoBuilder`: block arguments and operation results are definitions; operands are uses; nested operation results and child block arguments are also considered defined to avoid treating nested definitions as external uses. Uses are reduced by subtracting definitions.

The fixed-point computation starts with preorder block traversal and updates live-in sets using `use union out - def`. When a live-in grows, predecessors are queued. The worklist then repeatedly updates live-out from successor live-in sets and recomputes live-in until no predecessor needs revisiting.

Queries derive local intervals from `LivenessBlockInfo`. A value starts at the defining operation unless it is live-in or a block argument, in which case it starts at the block front. It ends at the block back if live-out, otherwise at the last user operation in the block. `resolveLiveness` traverses definition/use blocks and live-through successors to gather the full operation list.

## Dependencies
The implementation depends on MLIR IR classes for `Block`, `Operation`, `Region`, and `Value`, plus LLVM set utilities, `SetVector`, STL helpers, and raw streams. It does not depend on the Presburger code in this work item.

## Integration Points
The analysis integrates with any MLIR pass or utility that needs value lifetime information at block granularity. It handles nested regions by mapping nested uses back to ancestor blocks in the relevant region. `print`/`dump` provide stable textual output suitable for analysis tests and debugging.

## Risks
- The analysis is block-level and conservative around nested regions; callers needing operation-level dominance-sensitive behavior across regions must understand the ancestor-block mapping.
- `getLiveness(block)` can return null for blocks outside the analyzed root operation; most query methods assume valid blocks and dereference the result.
- `isDeadAfter` depends on intra-block ordering and live-out status, so passing an operation from a different block than the value's relevant interval gives misleading results.
- Fixed-point growth checks compare set sizes, relying on monotonic growth of live-in sets.

## Test/build signals
This file builds with MLIR Analysis and core IR support. Tests should cover single-block values, block arguments, successor live-through values, nested-region operands/results, `isDeadAfter` on last uses, and deterministic `print` output. The print path assigns stable ids during preorder traversal, which is a useful signal for filecheck-style tests.
