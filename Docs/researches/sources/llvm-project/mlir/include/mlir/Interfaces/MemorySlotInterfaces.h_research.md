# Research: sources/llvm-project/mlir/include/mlir/Interfaces/MemorySlotInterfaces.h

## Purpose
This header defines common C++ data structures for memory-slot promotion and destructuring interfaces, then includes generated operation and type interface declarations. It is the shared surface for mem2reg-like transformations.

## Important APIs/Data Structures
`MemorySlot` contains a pointer value and element type. `DestructurableMemorySlot` extends it with a map from index attributes to subelement types. `DeletionKind` encodes whether an operation should be kept or deleted after promotion. Generated includes are `MemorySlotOpInterfaces.h.inc` and `MemorySlotTypeInterfaces.h.inc`.

## Control Flow
Promotion/destructuring algorithms pass `MemorySlot` values through generated interfaces. Operations report promotable slots, safe accesses, rewiring behavior, and deletion requests using `DeletionKind`.

## Dependencies
The header includes dominance, op definition, and pattern match support. It relies on generated interface output from `MemorySlotInterfaces.td`.

## Integration Points
Mem2reg promotion, aggregate destructuring, safe access analysis, and region promotion transformations use these structures. Allocation, load/store-like, accessor, region, and type interfaces all share the same slot representation.

## Risks
`MemorySlot` assumes a unique pointer representing the slot and an element type coherent with users. If aliasing or out-of-bounds use exists but is not detected by interfaces, promotion becomes unsound. Generated include names split operation and type interfaces, so build rules must produce both.

## Test/Build Signals
Tests should cover slot identity, deletion scheduling, destructurable slot maps, generated op/type interface availability, and promotion transforms that delete or keep operations according to `DeletionKind`.
