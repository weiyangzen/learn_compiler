# Research: sources/llvm-project/mlir/lib/Dialect/LLVMIR/IR/LLVMMemorySlot.cpp

## Purpose

This file implements MLIR `MemorySlotInterfaces` behavior for LLVM dialect operations. It teaches promotion and SROA-style destructuring passes how LLVM `alloca`, `load`, `store`, GEP, debug, lifetime/invariant, memset, memcpy, memmove, array, and struct operations interact with promotable memory slots.

The implementation is deliberately conservative. It only promotes allocas in the entry block, refuses volatile accesses, rejects aggregate bitcasts for scalar conversion, bounds-checks rewritten accesses through `DataLayout`, and requires constant memory intrinsic sizes before deleting or splitting them.

## Important APIs/data structures

- `LLVM::AllocaOp::getPromotableSlots()` exposes an alloca result as `MemorySlot{ptr, elemType}` when the alloca is in the entry block.
- `LLVM::AllocaOp::getDestructurableSlots()` exposes one-element LLVM allocas whose element type implements `DestructurableTypeInterface`.
- `MemorySlot` carries the pointer and logical element type of a promotable allocation.
- `DestructurableMemorySlot` extends a slot with a map from subelement index attributes to subelement types.
- `LoadOp`, `StoreOp`, memory intrinsics, and `GEPOp` implement `loadsFrom`, `storesTo`, `getStored`, `canUsesBeRemoved`, `removeBlockingUses`, `ensureOnlySafeAccesses`, `canRewire`, and `rewire` hooks.
- `SubslotAccessInfo` records the parent aggregate index and byte offset inside the selected subslot for GEP-based destructuring.
- Helper conversion routines include `areConversionCompatible`, `castToSameSizedInt`, `castIntValueToSameSizedType`, `createExtractAndCast`, and `createInsertAndCast`.
- Helper memory-intrinsic templates include `getStaticMemIntrLen`, `definitelyWritesOnlyWithinSlot`, `memsetCanRewire`, `memsetGetStored`, `memcpyCanRewire`, and `memcpyRewire`.
- `LLVMStructType::getSubelementIndexMap`, `LLVMStructType::getTypeAtIndex`, `LLVMArrayType::getSubelementIndexMap`, and `LLVMArrayType::getTypeAtIndex` provide destructurable type metadata for LLVM aggregate types.

## Control Flow

Promotion starts at `AllocaOp`: entry-block allocas become promotable slots, default reaching definitions are `llvm.undef`, debug declares are converted to debug values for block arguments, and the original alloca is erased when promotion completes.

Load and store promotion follows a reaching-definition model. A load can be removed when its only blocking use is the slot pointer, its result type can be extracted from the slot element type, and the operation is not volatile. The replacement value is built by extracting the low or high bits depending on endianness and casting to the load result type. A store can be removed when it writes into the slot, does not store the slot pointer itself, is not volatile, and its value can be inserted into the current reaching definition. Narrow stores are merged into the old slot value with integer masks, shifts, and casts.

Discardable pointer-user operations either forward blocking uses to their users or delete themselves directly. Bitcast, address-space cast, launder, strip, and no-op GEP forward uses. Lifetime and invariant markers delete. `DbgDeclareOp` deletes but also requires replacement values, and `DbgValueOp` preserves debug variable information by replacing the optimized value with `undef` instead of dropping the operation.

GEP handling has two paths. No-op all-zero GEPs can be deleted by forwarding uses. For safety and destructuring, `gepToByteOffset` computes a constant byte offset through arrays and structs, respecting struct packing and ABI alignment. `getSubslotAccessInfo` maps that byte offset back to an aggregate element, rejects out-of-bounds and padding accesses, and lets rewiring replace the old GEP with a new GEP relative to the subslot pointer.

Memory intrinsic handling is template-based. `memset` and `memset.inline` can become reaching definitions for integer and floating slot types when the write length exactly matches the slot size. Their stored value is either a compile-time repeated byte pattern or a runtime repeated pattern assembled with shifts and ORs. During destructuring, memset operations are split across used subslots according to layout offsets. `memcpy`, `memcpy.inline`, and `memmove` use shared helpers: full-size, non-volatile copies can be removed, source-slot copies synthesize a store to the destination before deletion, and destructuring splits full aggregate copies into per-subslot copies.

## Dependencies

This file depends on LLVM dialect operation and type declarations from `LLVMDialect.h` and `LLVMTypes.h`, MLIR matchers and pattern building, `DataLayoutInterfaces`, and `MemorySlotInterfaces`. It uses LLVM ADT utilities such as `SmallVector`, `SmallPtrSet`, `DenseMap`, `TypeSwitch`, `STLExtras`, `APInt`, and debug logging.

Its behavior relies heavily on `DataLayout` for type sizes, ABI alignment, preferred alignment, pointer size, and target endianness. It also relies on LLVM dialect operations such as `UndefOp`, `DbgValueOp`, `PtrToIntOp`, `IntToPtrOp`, `BitcastOp`, `AddrSpaceCastOp`, `TruncOp`, `ZExtOp`, `LShrOp`, `ShlOp`, `AndOp`, `OrOp`, `ConstantOp`, `LoadOp`, `StoreOp`, `GEPOp`, `MemsetOp`, `MemsetInlineOp`, `MemcpyOp`, `MemcpyInlineOp`, and `MemmoveOp`.

## Integration Points

The primary integration point is MLIR's memory-slot promotion and destructuring infrastructure, including mem2reg and SROA-like transformations over LLVM dialect IR. LLVM dialect ops expose their promotion semantics through generated interface methods implemented here.

The file also integrates with debug-info preservation: `DbgDeclareOp` is lowered to `DbgValueOp` when block arguments replace memory, and optimized-out debug values are kept as `undef`.

Aggregate splitting integrates with `DestructurableTypeInterface`, implemented here for LLVM structs and small LLVM arrays. The array implementation intentionally limits destructuring to arrays of at most 16 elements, which constrains SROA expansion.

## Risks

- Endianness-sensitive bit extraction and insertion are subtle. A mismatch between `DataLayout` endianness and generated shifts/masks would silently produce wrong promoted values.
- Conversion support excludes aggregates, scalable vectors, and vectors of pointers. Transform callers must respect these refusals instead of forcing promotion.
- GEP offset analysis is constant-only and rejects negative indices, unsupported element types, out-of-bounds offsets, and padding. This avoids invalid rewrites but can limit optimization coverage.
- Struct layout calculations must stay aligned with `LLVMTypes.cpp` data-layout rules; divergence would make destructuring choose incorrect subslots.
- Memory intrinsic deletion requires exact static lengths for promotion, but safety checks allow in-bounds partial writes. Bugs in this distinction could either miss optimizations or delete writes incorrectly.
- `memcpyRewire` assumes exactly one side is the destructured slot and asserts this condition. Callers must only invoke it after `canRewire`-style checks.
- Debug rewrites preserve variable records but can introduce extra `undef` operations; later cleanups are expected to remove dead values.

## Test/build signals

Relevant signals are MLIR LLVM dialect and memory-slot/SROA tests that exercise mem2reg promotion, alloca destructuring, no-op GEP removal, GEP offset rewiring through structs and arrays, volatile access rejection, big-endian and little-endian narrowing stores/loads, debug declare/value preservation, memset promotion, and memcpy/memmove splitting.

Build signals include successful compilation of the LLVM dialect IR library and generated op interface declarations matching the methods implemented here. Runtime assertions in debug builds cover assumptions such as valid subslot indices, checked conversion compatibility, matched constant memset lengths, and expected source/destination relationships during memcpy rewiring.
