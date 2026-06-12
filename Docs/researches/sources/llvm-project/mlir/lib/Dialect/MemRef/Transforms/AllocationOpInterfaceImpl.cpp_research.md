# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/Transforms/AllocationOpInterfaceImpl.cpp

## Purpose

This file registers external `bufferization::AllocationOpInterface` models for MemRef allocation-like operations. The models let bufferization and allocation hoisting/promoting infrastructure create deallocations, clones, and promoted automatic allocations for MemRef ops.

## Important APIs/data structures

- `DefaultAllocationInterface` models `memref::AllocOp`.
- `DefaultAutomaticAllocationHoistingInterface` models `memref::AllocaOp`.
- `DefaultReallocationInterface` models `memref::ReallocOp`.
- `buildDealloc` creates `memref::DeallocOp`.
- `buildClone` creates `bufferization::CloneOp`.
- `getHoistingKind` declares whether allocations can be hoisted across loop and/or block boundaries.
- `buildPromotedAlloc` builds a `memref::AllocaOp` corresponding to an existing heap allocation.

## Control Flow

The external model for `memref.alloc` exposes deallocation construction, clone construction, loop/block hoisting permission, and promotion to `memref.alloca`. Promotion copies the original result type, operands, and attributes from the defining allocation operation.

The `memref.alloca` model only declares loop hoisting behavior. The `memref.realloc` model exposes deallocation construction for the reallocated result. Registration attaches all three external models as a MemRef dialect registry extension.

## Dependencies

The file depends on Bufferization's allocation interface and `bufferization::CloneOp`, MemRef IR operations, and MLIR dialect/operation infrastructure.

## Integration Points

`registerAllocationOpInterfaceExternalModels` is used by passes and tools that need allocation behavior without hard-coding MemRef operation types. Bufferization, ownership-based buffer deallocation, allocation hoisting, and promotion passes can query these models.

## Risks

Promotion assumes the allocation's defining op result type and operands are suitable for a same-shaped `memref.alloca`. Hoisting kinds are broad for `memref.alloc` and narrower for `memref.alloca`; incorrect consumers could extend allocation lifetime if they ignore these policies. The reallocation model only provides deallocation construction and does not model clone or promotion behavior.

## Test/build signals

Build coverage comes from the MemRef transforms library and Bufferization interface linkage. Tests should check that allocation-interface-based passes can deallocate `alloc` and `realloc`, clone `alloc`, promote eligible `alloc` to `alloca`, and respect hoisting policies.
