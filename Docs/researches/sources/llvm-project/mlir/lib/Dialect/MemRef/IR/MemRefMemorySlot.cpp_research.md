# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/IR/MemRefMemorySlot.cpp

## Purpose

`MemRefMemorySlot.cpp` implements memory-slot and destructurable-type interfaces for MemRef operations so MLIR promotion, Mem2Reg-style rewrites, and slot destructuring can reason about simple `memref.alloca`, `memref.load`, and `memref.store` patterns.

## Important APIs/data structures

- `nextIndex` and `walkIndicesAsAttr` enumerate static memref element coordinates as `ArrayAttr` index attributes.
- `memref::AllocaOp::getPromotableSlots` exposes single-element static `memref.alloca` results as promotable `MemorySlot`s.
- `memref::AllocaOp::getDefaultValue` creates `ub::PoisonOp` for an uninitialized promoted slot.
- `handlePromotionComplete`, `handleBlockArgument`, `getDestructurableSlots`, `destructure`, and `handleDestructuringComplete` implement allocation-side promotion/destructuring behavior for `AllocaOp`.
- `memref::LoadOp` implements load-side `MemorySlot` and destructurable-slot queries, removal, and rewiring.
- `memref::StoreOp` implements store-side `MemorySlot` and destructurable-slot queries, removal, and rewiring.
- `getAttributeIndexFromIndexOperands` converts constant load/store indices into an attribute key when they are statically valid for the memref shape.
- `MemRefDestructurableTypeExternalModel` attaches `DestructurableTypeInterface` behavior to `MemRefType`.
- `registerMemorySlotExternalModels(DialectRegistry &registry)` registers the external model on the builtin dialect extension hook.

## Control Flow

Promotion starts with `AllocaOp::getPromotableSlots`, which only returns a slot for static one-element memrefs. Loads from that slot can be removed when the only blocking use is the slot pointer and the load result type matches the element type; removal replaces load uses with the reaching definition. Stores to that slot can be removed when they store a non-pointer value of the slot element type; the stored value becomes the reaching definition.

Destructuring handles small static memrefs with more than one and at most sixteen elements. The external type model maps every static coordinate to the memref element type. `AllocaOp::destructure` creates one scalar zero-rank memref alloca per used index and returns a map from index attribute to subslot. Loads and stores with constant valid indices can then be rewired to the corresponding subslot and have their index operands cleared.

## Dependencies

The file depends on MemRef memory-slot headers and ops, UB poison ops, built-in dialect/types, IR matchers, `MemorySlotInterfaces`, LLVM `ArrayRef`, `TypeSwitch`, and error handling. It also depends on `MemRefType` having promised `DestructurableTypeInterface` registration from dialect initialization.

## Integration Points

These implementations integrate MemRef with MLIR's memory-slot promotion infrastructure. The interfaces are consumed by passes that promote allocas to SSA values or split aggregate-like memory slots into smaller slots. The external model registration must be added to a `DialectRegistry` for destructuring queries on `MemRefType` to succeed.

## Risks

Promotion is deliberately narrow: only static one-element allocas are promotable, and load/store removal requires exact type and pointer-use conditions. Destructuring only supports static shapes with two to sixteen elements; larger or dynamic memrefs are rejected to avoid excessive slot explosion and unknown indexing. Rewiring requires constant in-bounds indices, so any dynamic access blocks destructuring. `getDefaultValue` uses poison, so downstream semantics must tolerate uninitialized reads being represented as UB poison after promotion.

## Test/build signals

Tests should cover promoting a single-element `memref.alloca` through load/store pairs, preserving behavior with uninitialized loads as poison, rejecting multi-element promotion, destructuring small static memrefs with constant indices, and rejecting dynamic or out-of-bounds indices. Build signals include successful linkage against `MLIRMemorySlotInterfaces` and `MLIRUBDialect`, plus registration of the external model through `registerMemorySlotExternalModels`.
