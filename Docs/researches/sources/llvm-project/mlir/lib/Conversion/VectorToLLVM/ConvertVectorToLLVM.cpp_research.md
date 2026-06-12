# Research: sources/llvm-project/mlir/lib/Conversion/VectorToLLVM/ConvertVectorToLLVM.cpp

## Purpose

This file provides the core Vector-to-LLVM conversion patterns. It lowers low-rank vector operations, memory operations, reductions, masks, shuffles, insert/extract operations, scalable vector helpers, printing, interleave/deinterleave, element construction/deconstruction, and selected matrix intrinsics to the LLVM dialect.

It also registers a Vector dialect conversion interface so the generic ConvertToLLVM pipeline can request Vector-to-LLVM patterns.

## Important APIs/data structures

- Alignment helpers: `getVectorAlignment`, `getMemRefAlignment`, and `getVectorToLLVMAlignment`.
- Memory helpers: `isMemRefTypeSupported`, `getIndexedPtrs`, and `computeContiguousStrides`.
- Aggregate/vector element helpers: `insertOne`, `extractOne`, and `getAsLLVMValue`.
- Load/store patterns: `VectorLoadStoreConversion`, `VectorGatherOpConversion`, `VectorScatterOpConversion`, `VectorExpandLoadOpConversion`, and `VectorCompressStoreOpConversion`.
- Reduction infrastructure: neutral marker classes, `createReductionNeutralValue`, `getOrCreateAccumulator`, vector-length helpers, integer/floating reduction lowerers, and `VectorReductionOpConversion`.
- Masked lowering: `VectorMaskOpConversionBase` and `MaskedReductionOpConversion`.
- Core vector patterns: `VectorBitCastOpConversion`, `VectorShuffleOpConversion`, `VectorExtractOpConversion`, `VectorInsertOpConversion`, `VectorFMAOp1DConversion`, `VectorTypeCastOpConversion`, and `VectorCreateMaskOpConversion`.
- Scalable vector patterns: `VectorScalableInsertOpLowering`, `VectorScalableExtractOpLowering`, and `VectorScalableStepOpLowering`.
- Runtime print lowering: `VectorPrintOpConversion`.
- Broadcast/interleave/element patterns: scalar broadcast lowerings, `VectorInterleaveOpLowering`, `VectorDeinterleaveOpLowering`, `VectorFromElementsLowering`, and `VectorToElementsLowering`.
- Matrix lowering patterns: `VectorFMAOpNDRewritePattern`, `ContractionOpToMatmulOpLowering`, and `TransposeOpToMatrixTransposeOpLowering`.
- Public population APIs: `populateVectorRankReducingFMAPattern`, `populateVectorContractToMatrixMultiply`, `populateVectorTransposeToFlatTranspose`, and `populateVectorToLLVMConversionPatterns`.
- Dialect interface: `VectorToLLVMDialectInterface` and `registerConvertVectorToLLVMInterface`.

## Control Flow

The main population function `populateVectorToLLVMConversionPatterns` adds only conversion patterns. It starts with reductions and scalable mask creation, then adds memory, shuffle, extract/insert, FMA, print, type-cast, vector-scale, expand/compress, broadcast, scalable insert/extract, masked reduction, interleave/deinterleave, element construction/deconstruction, and scalable step patterns.

Most patterns are direct `ConvertOpToLLVMPattern` rewrites. 1-D loads and stores compute a strided element pointer and emit `llvm.load`, `llvm.store`, or masked variants. Gather/scatter build vector-of-pointer values using LLVM GEP and lower to masked gather/scatter intrinsics. Expand/compress use LLVM masked expandload/compressstore intrinsics.

Reductions dispatch by `vector::CombiningKind`. Integer reductions map to LLVM vector reduction intrinsics and optional scalar accumulator combination. Floating reductions use LLVM reduction intrinsics with converted fastmath flags and optional reassociation. Masked reductions lower to VP reduction intrinsics where available; `fmaximum` and `fminimum` use a select-with-neutral workaround because matching masked intrinsics are unavailable.

N-D vectors are modeled as nested LLVM arrays of 1-D vectors. Extract and insert patterns therefore use `llvm.extractvalue`/`llvm.insertvalue` for aggregate levels and `llvm.extractelement`/`llvm.insertelement` for scalar positions. Dynamic aggregate indices are rejected because LLVM aggregate operations require static indices.

Broadcasts from scalars build poison vectors and use insert/shuffle for low-rank vectors; higher-rank broadcasts construct nested aggregate descriptors by inserting the broadcasted 1-D vector into every aggregate position. Printing lowers scalar print operations to calls to runtime helper functions, while vector-shaped prints are expected to have been lowered earlier.

Matrix helper patterns are registered separately. Rank-reducing FMA recursively lowers N-D FMA into lower-rank FMA operations. Contraction-to-matrix-multiply rewrites supported row-major matmul contractions through shape casts and `llvm.intr.matrix.multiply`, then adds the accumulator. Transpose-to-flat-transpose lowers 2-D fixed-size transposes through `llvm.intr.matrix.transpose`.

## Dependencies

The file depends on LLVM common conversion, LLVM dialect operations and runtime print helpers, Arith dialect and fastmath conversion utilities, MemRef descriptors, Vector dialect and vector lowering utilities, maskable operation interfaces, LLVM IR type translation, and dialect conversion infrastructure.

## Integration Points

- `populateVectorToLLVMConversionPatterns` is the core API used by the pass in `ConvertVectorToLLVMPass.cpp`.
- `populateVectorRankReducingFMAPattern`, `populateVectorContractToMatrixMultiply`, and `populateVectorTransposeToFlatTranspose` are progressive vector-to-vector or vector-to-LLVM-intrinsic helper APIs used before final conversion.
- `registerConvertVectorToLLVMInterface` installs a `ConvertToLLVMPatternInterface` on the Vector dialect for generic LLVM conversion pipelines.
- The conversion assumes earlier Vector-to-Vector and Vector-to-SCF passes lower unsupported high-rank transfers, vector prints, and other complex operations.

## Risks

- Many patterns only support 0-D or 1-D vectors directly; higher-rank cases must be lowered or represented as nested aggregates.
- Gather/scatter require last-dimension unit stride and a resolvable memref address space.
- Aggregate extract/insert rejects dynamic positions because LLVM aggregate indices are static.
- `vector.type_cast` only supports static shapes and contiguous static layouts.
- Scalable `vector.create_mask` is limited to rank-1 scalable masks and has special 32-bit index clamping behavior.
- Print lowering requires a surrounding `ModuleOp` and runtime helper declarations; vector prints must be decomposed before this conversion.
- Matrix multiply and transpose intrinsic lowering reject scalable vectors and unsupported indexing maps.

## Test/build signals

Tests should cover 1-D load/store and masked load/store alignment choices, gather/scatter pointer-vector construction, expand/compress defaults, all integer and floating reduction kinds, masked reductions including `fmaximum`/`fminimum`, aggregate extract/insert static-index behavior, scalar broadcasts to low and high ranks, scalable step/create-mask/insert/extract, print helper emission, interleave/deinterleave fixed and scalable paths, from/to-elements lowering, static contiguous `vector.type_cast`, matrix multiply contraction lowering, and matrix transpose lowering.
