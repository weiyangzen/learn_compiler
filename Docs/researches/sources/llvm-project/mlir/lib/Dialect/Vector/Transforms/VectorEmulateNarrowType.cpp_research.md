# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/VectorEmulateNarrowType.cpp

## Purpose

This file implements target-independent vector rewrites for emulating narrow integer element types, such as `i2` and `i4`, with wider byte-aligned container types. It covers vector loads, stores, masked loads/stores, transfer reads, selected bitcast/extension/truncation forms, and narrow-element transpose rewrites.

The memory-side patterns expect memref operands to have already been converted and flattened by the narrow-type type converter and memref flattening helpers. The arithmetic-side rewrites avoid relying on low-level LLVM peepholes by expanding packed sub-byte operations into explicit shuffles, bitwise masks, shifts, interleaves, deinterleaves, and casts.

## Important APIs/data structures

- Type aliases: `VectorValue` for typed vector values and `MemRefValue` for typed memref values.
- Mask helper: `getCompressedMaskOp` compresses element masks to container-element masks, supporting `vector.create_mask`, `vector.constant_mask`, and 1-D dense constant masks, while preserving trailing `vector.extract` chains.
- Slice helpers: `staticallyExtractSubvector`, `staticallyInsertSubvector`, `dynamicallyExtractSubVector`, and `dynamicallyInsertSubVector`.
- Memory helpers: `emulatedVectorLoad`, `downcastSelectAndUpcast`, `atomicRMW`, `nonAtomicRMW`, and `extractSliceIntoByte`.
- Conversion patterns: `ConvertVectorStore`, `ConvertVectorMaskedStore`, `ConvertVectorLoad`, `ConvertVectorMaskedLoad`, and `ConvertVectorTransferRead`.
- Bit provenance structures: `SourceElementRange`, `SourceElementRangeList`, `BitCastBitsEnumerator`, and `BitCastRewriter`.
- Arithmetic rewrites: `RewriteBitCastOfTruncI`, `RewriteExtOfBitCast`, `RewriteAlignedSubByteIntExt`, `RewriteAlignedSubByteIntTrunc`, and `RewriteVectorTranspose`.
- Public population APIs: `populateVectorNarrowTypeEmulationPatterns`, `populateVectorNarrowTypeRewritePatterns`, `populateVectorTransposeNarrowTypeRewritePatterns`, and `populateMemRefFlattenAndVectorNarrowTypeEmulationPatterns`.

## Control Flow

The memory conversion patterns are dialect-conversion patterns driven by `arith::NarrowTypeEmulationConverter`. They infer the original emulated element type from the vector operation and the container type from the converted memref operand. Each pattern checks that container bits are divisible by emulated bits, computes a linearized memref index through `memref::ExtractStridedMetadataOp` and `memref::getLinearizedMemRefOffsetAndSize`, then rewrites the vector operation in terms of container elements.

`ConvertVectorLoad` and `ConvertVectorTransferRead` load enough container elements to cover the requested narrow elements, bitcast them back to the narrow vector shape, and extract a static or dynamic subvector when the access is not container-aligned. `ConvertVectorMaskedLoad` additionally compresses the mask, embeds the passthrough vector at the relevant intra-container offset, emits a wider `vector.maskedload`, and selects with the original mask to restore narrow-element passthrough semantics.

`ConvertVectorStore` has an aligned fast path that bitcasts and stores full container elements. For unaligned or partial stores, it emits leading and trailing read-modify-write sequences and middle full-width stores. RMWs use `memref.generic_atomic_rmw` by default, or a non-atomic load/select/store sequence when configured. `ConvertVectorMaskedStore` performs a wider masked load of old data, selects narrow elements with the original mask, repacks, and emits a container-width masked store with a compressed mask.

The arithmetic rewrite path first models how bits flow between source and target vector elements. `BitCastBitsEnumerator` partitions target element bits into source element ranges, and `BitCastRewriter` turns those ranges into repeated `vector.shuffle`, `arith.andi`, shift, and `arith.ori` steps. Specialized aligned rewrites handle common `i2`/`i4` extension and `i8 -> i4` truncation through byte bitcasts plus interleave/deinterleave operations.

## Dependencies

The file depends on Affine, Arith, MemRef, Vector, and dialect conversion infrastructure. It uses `NarrowTypeEmulationConverter`, memref linearization utilities, static value utilities, vector rewrite pattern declarations, `DenseElementsAttr`, `TypeSwitch`, LLVM math helpers, and MLIR debug logging.

## Integration Points

- The public population functions are consumed by vector/narrow-type emulation pipelines.
- `populateMemRefFlattenAndVectorNarrowTypeEmulationPatterns` explicitly combines memref flattening of vector ops with vector narrow-type emulation.
- The memory patterns assume converted memref element types and mostly rank-1 vector operations after prior flattening.
- The rewrite-only patterns complement later LLVM lowering by replacing difficult packed bitcasts, extensions, truncations, and transposes before backend conversion.

## Risks

- Most memory patterns only support rank-1 vectors and require prior memref flattening.
- Supported narrow element widths are limited; aligned extension/truncation paths are focused on `i2` and `i4`, and some TODOs call out missing non-power-of-two or odd-size support.
- Dynamic intra-container offsets are only partially supported through extract/insert chains; store front padding still rejects some dynamic cases.
- Atomic RMW is the default for partial stores, but callers can disable it, trading correctness under contention for simpler IR.
- Mask compression only recognizes a limited set of mask producers.
- Several comments note untested or under-specified offset/stride cases in memref linearization.

## Test/build signals

Useful tests should cover aligned and unaligned `vector.load`, `vector.store`, `vector.maskedload`, `vector.maskedstore`, and `vector.transfer_read` for `i2` and `i4`; static and dynamic intra-byte offsets; atomic and non-atomic partial store modes; compressed masks from create, constant, and dense constant masks; full-width middle stores with partial leading/trailing bytes; bitcast-of-trunc and ext-of-bitcast rewrites; signed and unsigned sub-byte extension to integers and floats; aligned `i8 -> i4` truncation; and sub-byte vector transpose rewrites.
