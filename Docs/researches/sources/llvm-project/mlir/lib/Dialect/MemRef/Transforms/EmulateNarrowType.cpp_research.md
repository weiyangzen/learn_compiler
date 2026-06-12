# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/Transforms/EmulateNarrowType.cpp

## Purpose

This file implements MemRef-side support for narrow integer/float type emulation. It converts memrefs with element widths smaller than a configured load/store width into packed wider-element memrefs, then rewrites allocation, access, cast, view, and shape operations to operate on the packed representation.

## Important APIs/data structures

- `convertCastingOp` rewrites `memref.reinterpret_cast` to converted packed types under strict contiguity, stride, size, and offset-alignment constraints.
- Bit/index helpers include `getOffsetForBitwidth`, `getSubByteWriteMask`, `getIndicesForLoadOrStore`, and `getLinearizedSrcIndices`.
- Conversion patterns cover `AllocOp`, `AllocaOp`, `AssumeAlignmentOp`, `CopyOp`, `DeallocOp`, `LoadOp`, `CastOp`, `MemorySpaceCastOp`, `ReinterpretCastOp`, `StoreOp`, `SubViewOp`, `CollapseShapeOp`, and `ExpandShapeOp`.
- `populateMemRefNarrowTypeEmulationPatterns` registers MemRef conversion patterns and extract-strided-metadata resolving patterns.
- `populateMemRefNarrowTypeEmulationConversions` adds a `MemRefType` conversion to `arith::NarrowTypeEmulationConverter`.
- `getLinearizedShape` computes the packed rank-1 shape using ceil division by the packing factor, with rank-0 preserved.

## Control Flow

The type conversion maps eligible int/float memref element types narrower than the configured load/store width to integer memrefs of the load/store width. Ranked memrefs are linearized to rank 1, with dynamic shapes becoming a single dynamic dimension. Static nonzero offsets are scaled only if exactly divisible by the target width.

Allocation conversion computes the packed linearized allocation size and rewrites `alloc`/`alloca`; rank-0 allocations are preserved as rank-0. Load conversion linearizes original indices, loads the packed word, shifts by the intra-word bit offset, masks or truncates to the emulated element type, and bitcasts for float results. Store conversion extends or bitcasts the source value, aligns it to the correct bit position, then either performs a non-atomic read-modify-write sequence or emits two atomic RMW ops for subword updates.

Casts and memory-space casts are forwarded through converted types. `reinterpret_cast` and `subview` conversion are limited to row-major contiguous static-size cases with innermost stride one and proven or assumed offset alignment. Collapse/expand shape become no-ops after conversion if the adapted source is already rank 1.

## Dependencies

The file depends on Affine IR for composed affine index arithmetic, Arith IR and narrow type conversion utilities, MemRef IR/transforms/utilities, Vector IR, MLIR builders and dialect conversion, and LLVM math/format helpers.

## Integration Points

The pattern population function is used by the Arith narrow type emulation pipeline after the type converter is configured. MemRef conversions must stay aligned with `NarrowTypeEmulationConverter` so that loaded/stored element values, memref element types, and packed memory layout agree. The file also calls `populateResolveExtractStridedMetadataPatterns` to clean up metadata extraction introduced during linearization.

## Risks

The transformation is intentionally partial. It requires `dstBits % srcBits == 0`, rejects unsupported strides, rejects dynamic sizes for subview/reinterpret-cast conversion, and rejects dynamic offsets unless `assumeAligned` is set. Subbyte stores are only atomic when `disableAtomicRMW` is false; non-atomic read-modify-write can race. The implementation comments say only big-endian-style bit placement is currently supported. Incorrect offset divisibility or layout assumptions can corrupt packed memory accesses.

## Test/build signals

Tests should cover packed alloc/allocation sizes, rank-0 memrefs, load extraction, store masking, atomic and non-atomic store modes, floats via bitcast, casts and memory-space casts, copy/dealloc forwarding, reinterpret/subview accepted and rejected cases, dynamic shape linearization, dynamic offset behavior with and without `assumeAligned`, and collapse/expand no-op conversion. Build signals include linkage to Arith narrow emulation, Affine, MemRef utilities, and dialect conversion.
