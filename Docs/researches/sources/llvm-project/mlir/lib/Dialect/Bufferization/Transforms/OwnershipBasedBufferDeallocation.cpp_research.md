# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Transforms/OwnershipBasedBufferDeallocation.cpp

## Purpose
This file implements ownership-based buffer deallocation. It computes where `bufferization.dealloc` operations are needed, tracks dynamic ownership booleans through control flow, inserts clones when returning memrefs without guaranteed ownership, and optionally extends private function signatures with ownership results.

## Important APIs/data structures
The public API is `bufferization::deallocateBuffersOwnershipBased(FunctionOpInterface, DeallocationOptions, SymbolTableCollection &)`. The pass wrapper is `OwnershipBasedBufferDeallocationPass`. The main engine is `BufferDeallocation`, which owns a `DeallocationState` and `DeallocationOptions`.

Important helpers and structures include `Backedges` for explicit-control-flow loop detection, `materializeUniqueOwnership`, `materializeMemrefWithGuaranteedOwnership`, `appendOpResults`, `populateRemainingOwnerships`, and handlers for `MemoryEffectOpInterface`, `RegionBranchOpInterface`, `CallOpInterface`, `BranchOpInterface`, and `RegionBranchTerminatorOpInterface`.

## Control Flow
The pass walks non-external `func.func` operations. For each function, `BufferDeallocation::deallocate` verifies preconditions, processes blocks in forward dominance order, initializes ownership for live-ins and block arguments, then handles each operation through supported interfaces. Allocation effects create owned buffers to deallocate; free effects are rejected unless marked manual; calls and region branches propagate or create ownership booleans; terminators insert `bufferization.dealloc` before exiting blocks or returning. Function signatures are updated from return operands after dynamic ownership additions.

## Dependencies
It depends on BufferDeallocationOpInterface, Bufferization ops, ControlFlow ops, Func, MemRef, SCF, iterator utilities, and control-flow interfaces.

## Integration Points
This pass produces `bufferization.dealloc`, which `LowerDeallocations.cpp` later lowers. It also interacts with call boundaries, private function visibility, structured control-flow region interfaces, and memory-effect annotations on allocation/free ops.

## Risks
Explicit-control-flow loops are rejected; only structured loops are supported. Terminators with multiple successors are broadly unsupported despite comments mentioning `cf.cond_br`, so CFG-heavy IR may fail. Unknown memory effects are rejected. The local source contains duplicated text and a duplicated `allocEffect` declaration in the memory-effect handler, which is a build-risk signal if this source is compiled as-is.

## Test/build signals
Tests should cover allocation/free ownership, branch ownership forwarding, structured loops, private dynamic ownership function signatures, return cloning, manual deallocation attributes, unsupported explicit loops, unknown effects, and lowering handoff to `bufferization.dealloc`.
