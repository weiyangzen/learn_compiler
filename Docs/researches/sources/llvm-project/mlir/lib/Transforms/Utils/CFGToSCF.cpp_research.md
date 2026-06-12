# Research: sources/llvm-project/mlir/lib/Transforms/Utils/CFGToSCF.cpp

## Purpose

`CFGToSCF.cpp` implements a utility that converts control-flow graph regions into structured control-flow regions. It handles single-entry regions, multiple return-like exits, cycles, irreducible control flow, and multi-successor branches through a `CFGToSCFInterface` supplied by the target dialect or transform.

## Important APIs/Data Structures

- `CFGToSCFInterface` is the key integration interface for creating switches, branches, structured loops, structured branch regions, undefined values, and unreachable terminators.
- `Edge` wraps a CFG edge as a source block plus successor index and exposes successor retargeting and mutable successor operands.
- `CycleEdges` groups entry, exit, and back edges for SCCs representing cycles.
- `EdgeMultiplexer` creates a new dispatch block that funnels multiple incoming edges to original destinations, carrying block arguments, discriminator values, and optional extra arguments.
- `ReturnLikeExitCombiner` rewrites equivalent return-like operations to branch to a single combined exit block.
- `StructuredLoopProperties` records the latch, repeat condition, and exit block created while normalizing a cycle.

## Control Flow

`transformCFGToSCF()` rejects empty or single-block regions, checks preconditions, caches interface-created undefined and switch constants, combines return-like exits, invalidates dominance, and then processes a worklist of region entry blocks. For each entry it first calls `transformCyclesToSCFLoops()` and then `transformToStructuredCFBranches()`, adding newly created subregions back to the worklist.

Cycle lifting uses SCC iteration to find cycles. Multiple entry/back edges are normalized through an `EdgeMultiplexer`; `createSingleExitingLatch()` creates a latch with one back edge and one exit edge; `transformToReduceLoop()` makes loop-carried and escaping values available as structured loop results; then the interface creates a structured do-while loop.

Branch lifting examines the first multi-successor branch in a region, partitions successor-dominated blocks into conditional regions, creates or normalizes a continuation block, builds a structured branch-region op, inserts region terminators, replaces continuation arguments with op results, and splices continuation operations back into the entry block.

## Dependencies

The file depends on control-flow interfaces, side-effect interfaces, LLVM depth-first and SCC iterators, map/set containers, and the CFG-to-SCF public header. It also uses dominance information supplied by the caller. All dialect-specific operation creation is delegated to `CFGToSCFInterface`.

## Integration Points

Callers use `mlir::transformCFGToSCF(Region &, CFGToSCFInterface &, DominanceInfo &)`. The interface must support branch creation, switch creation, structured loop creation, structured branch-region creation, region terminators, undef values, switch values, unreachable terminators, and convertibility checks for multi-successor terminators. Branch terminators must implement `BranchOpInterface`.

## Risks

The transformation mutates CFG topology heavily: blocks are created, moved into regions, spliced, erased, and retargeted. Preconditions reject unreachable blocks, side-effecting terminators, non-`BranchOpInterface` successor terminators, and operation-produced successor operands. Failure after blocks have moved is partially handled by splicing conditional-region blocks back to the parent, but the code comments note this is a graceful-failure repair rather than a full rollback. Correct dominance invalidation is critical because the algorithm repeatedly queries and mutates dominance-sensitive structures.

## Test/Build Signals

Tests should cover reducible and irreducible cycles, multi-entry loops, loops with no exits, escaping loop values, conditional regions with empty branches, mixed continuation and return-like exits, multiple equivalent return-like operations, precondition failures, and interface creation failures. Build signals include linkage to control-flow interfaces and correct implementation of every `CFGToSCFInterface` callback required by this utility.
