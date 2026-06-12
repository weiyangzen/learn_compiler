# Research: sources/llvm-project/mlir/include/mlir/Interfaces/MemorySlotInterfaces.td

## Purpose
This TableGen file defines the memory-slot interface suite for promoting memory to SSA values, removing blocking uses, promoting through regions, destructuring aggregate slots, and proving safe slot access.

## Important APIs/Data Structures
Interfaces include `PromotableAllocationOpInterface`, `PromotableMemOpInterface`, `PromotableOpInterface`, `PromotableRegionOpInterface`, `DestructurableAllocationOpInterface`, `SafeMemorySlotAccessOpInterface`, `DestructurableAccessorOpInterface`, and `DestructurableTypeInterface`. Core data structures are `MemorySlot`, `DestructurableMemorySlot`, `DeletionKind`, `DataLayout`, reaching definitions, blocking-use sets, and subslot maps.

## Control Flow
Promotion starts by asking allocators for owned slots and default values. Memory ops report loads/stores, provide stored values, prove blocking uses removable, and rewrite themselves without deleting directly. Region ops set up region entry reaching definitions and finalize exit reaching definitions. Destructuring discovers used indices, creates subslots, rewires accessors, and completes cleanup through allocator hooks.

## Dependencies
The file includes `mlir/IR/OpBase.td` and references C++ support types from `MemorySlotInterfaces.h`, `DataLayout`, `OpBuilder`, LLVM pointer sets/maps, and MLIR region/block/value types.

## Integration Points
The suite underpins MLIR mem2reg and aggregate-slot optimization. Dialect allocation, load, store, address-calculation, and region-control ops implement these interfaces to make generic memory-to-SSA promotion possible.

## Risks
Most methods explicitly forbid IR mutation during analysis and forbid direct deletion during rewrite; violating those rules can corrupt the global promotion algorithm. Promotion assumes slot content is reachable only through the slot pointer and has no aliasing. Region finalization has strict constraints against changing control flow or modifying slot-interacting operations.

## Test/Build Signals
Tests should cover promotable slot discovery, default reaching definitions, load/store transfer, blocking-use expansion, deletion scheduling, region entry/exit definitions, destructuring used indices, unsafe access rejection, and coherent `DestructurableTypeInterface` index maps. Build success requires generated op and type interface outputs.
