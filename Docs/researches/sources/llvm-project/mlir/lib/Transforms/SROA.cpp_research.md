# Research: sources/llvm-project/mlir/lib/Transforms/SROA.cpp

## Purpose

`SROA.cpp` implements scalar replacement of aggregates for MLIR memory slots. It destructures aggregate-like memory slots into subslots when all uses can be proven safe or can be promoted out of blocking uses.

## Important APIs/Data Structures

- `DestructurableAllocationOpInterface` supplies destructurable slots and creates replacement subslots.
- `DestructurableMemorySlot` describes a slot pointer, element type, and subelement types.
- `DestructurableAccessorOpInterface` recognizes and rewires direct aggregate accessors.
- `SafeMemorySlotAccessOpInterface` proves indirect subslot uses safe.
- `PromotableOpInterface` removes blocking uses that prevent destructuring.
- `MemorySlotDestructuringInfo` records used indices, blocking uses per user, and accessors requiring rewiring.
- `SROAStatistics` tracks destructured slot count, memory-beneficial destructures, and maximum subelement amount.

## Control Flow

`computeDestructuringInfo()` first rejects unused slots and then scans immediate uses. Accessors that can rewire are recorded; other uses become blocking uses. A worklist recursively checks subslots that must be safely used. The forward slice of the slot is then processed so any operation with blocking uses must implement `PromotableOpInterface` and agree to remove those uses, possibly registering new blocking uses.

`destructureSlot()` creates subslots at the start of the slot's parent block, updates statistics, topologically orders users to rewire, and processes them in reverse order. Accessors are rewired; promotable operations remove blocking uses. Operations that report `DeletionKind::Delete` are erased. The allocator is notified after destructuring and may produce a new allocator for further work.

`tryToDestructureMemorySlots()` repeatedly processes allocator worklists until a full round makes no changes. The pass `runOnOperation()` gathers allocators per non-empty region, obtains data layout analysis, and invokes the utility.

## Dependencies

The file depends on MLIR data layout analysis, slice analysis, topological sort utilities, memory slot interfaces, generated pass declarations, and LLVM debug logging. Its correctness is mostly delegated to the memory-slot interfaces implemented by dialect operations.

## Integration Points

The file provides the public utility `mlir::tryToDestructureMemorySlots()` and the generated `SROA` pass. Allocator, accessor, safe-access, and promotable interfaces are the central extension points. `DataLayoutAnalysis` supplies layout information for interface queries. New allocators returned by `handleDestructuringComplete()` re-enter the destructuring worklist.

## Risks

The transformation is conservative: any unpromotable blocking use prevents destructuring. Destructuring one slot may invalidate other slots from the same allocator, so the code breaks after one destructure per allocator round. Rewiring order matters; the implementation topologically sorts and then reverses users to avoid use-before-definition issues. Interface implementations must correctly report safe access, used indices, and deletion semantics.

## Test/Build Signals

Tests should cover successful accessor rewiring, blocking-use promotion chains, rejection of unpromotable uses, recursive destructuring through newly created allocators, statistics updates, and preservation of analyses when no changes occur. Build signals include linkage to memory slot interfaces, data layout analysis, and topological sort utilities.
