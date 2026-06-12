# Research: sources/llvm-project/mlir/lib/Conversion/VectorToGPU/VectorToGPU.cpp

## Purpose

This file implements lowering from Vector dialect matrix fragments to GPU dialect MMA operations. It supports two modes: a generic GPU subgroup MMA path using `gpu::MMAMatrixType` and an NVGPU path that produces NVVM-compatible `nvgpu.mma.sync` support operations, including `nvgpu.ldmatrix` when possible.

The conversion is slice-based. It identifies chains around vector contractions and supported elementwise operations, validates that every operation in the slice can be represented as MMA fragments, then rewrites the slice in topological order while maintaining a value mapping from original vector values to GPU/NVGPU fragment values.

## Important APIs/data structures

- `getXferIndices(...)`: computes adjusted transfer indices from a transfer permutation map and an affine offset map.
- `contractSupportsMMAMatrixType(...)`, `transferReadSupportsMMAMatrixType(...)`, `transferWriteSupportsMMAMatrixType(...)`, and related helpers: validate operations for MMA conversion.
- `getStaticallyKnownRowStride(...)`: extracts the row stride needed by GPU subgroup matrix load/store ops from statically laid-out memrefs.
- `convertElementwiseOpToMMA(...)`: maps supported arithmetic elementwise operations to `gpu::MMAElementwiseOp`.
- `getSliceContract(...)` and `getOpToConvert(...)`: build and topologically sort operation slices that should be converted together.
- `PrepareContractToGPUMMA`: canonicalizes supported contraction indexing maps into row-major matmul form, inserting transposes where necessary.
- `CombineTransferReadOpTranspose`: folds vector transpose operations into transfer read permutation maps, looking through extension ops.
- Generic GPU converters: `convertTransferReadOp`, `convertTransferWriteOp`, `convertContractOp`, `convertConstantOp`, `convertBroadcastOp`, `convertForOp`, `convertYieldOp`, and `convertElementwiseOp`.
- NVGPU converters: `convertTransferReadToLoads`, `creatLdMatrixCompatibleLoads`, `createNonLdMatrixLoads`, `convertTransferWriteToStores`, `convertExtractStridedSlice`, `convertContractOpToMmaSync`, and `convertConstantOpMmaSync`.
- Public entry points: `populatePrepareVectorToMMAPatterns`, `convertVectorToMMAOps`, `convertVectorToNVVMCompatibleMMASync`, and `createConvertVectorToGPUPass`.

## Control Flow

The pass first runs preparation patterns. In generic GPU mode, these patterns canonicalize vector contractions to standard matmul maps and fold transposes into reads. In NVGPU mode, it uses vector canonicalization for matmul-to-MMT form and also folds transfer-read transposes.

After preparation, the pass invokes one of two conversion functions. Both call `getOpToConvert`, which walks the root operation looking for contractions and supported elementwise operations, expands backward and forward slices through vector-producing and vector-consuming operations, rejects slices containing unsupported operations, and topologically sorts the accepted set.

In generic GPU mode, `convertVectorToMMAOps` processes the sorted operations. Transfer reads become `gpu.subgroup_mma_load_matrix`, transfer writes become `gpu.subgroup_mma_store_matrix`, contractions become `gpu.subgroup_mma_compute`, splat constants and scalar broadcasts become `gpu.subgroup_mma_constant_matrix`, elementwise operations become `gpu.subgroup_mma_elementwise`, and `scf.for`/`scf.yield` are rewritten to thread MMA fragment values through loop iter args.

In NVGPU mode, `convertVectorToNVVMCompatibleMMASync` converts transfer reads either to `nvgpu.ldmatrix` or distributed scalar/vector loads based on shared memory layout, tile width, transpose constraints, and NVGPU warp matrix metadata. Contractions become `nvgpu.mma.sync`, stores are distributed per lane with `vector.store`, and extract-strided-slice operations are rewritten over thread-owned register-fragment vectors.

## Dependencies

The implementation uses Vector, GPU, NVGPU, MemRef, Arith, Affine, SCF, and structured-op utilities. It relies on NVGPU MMA utilities for warp matrix metadata, register fragment types, ldmatrix parameters, and lane/value coordinate maps. It also uses slice analysis and topological sorting to build conversion regions, plus greedy pattern rewriting for preparation.

## Integration Points

- `populatePrepareVectorToMMAPatterns` is the preparation hook for callers that need canonicalization before conversion.
- `convertVectorToMMAOps` is the generic GPU conversion entry point.
- `convertVectorToNVVMCompatibleMMASync` is the NVGPU/NVVM-compatible entry point.
- `createConvertVectorToGPUPass(bool useNvGpu)` constructs a pass selecting between those two paths.
- The conversion integrates with `scf.for` by cloning loop signatures to carry converted MMA values alongside original values.

## Risks

- The matcher is deliberately narrow. Transfers require unmasked, in-bounds 2-D vectors and statically recoverable row strides in generic GPU mode.
- i8 transfer reads require a single signed or unsigned extension use so the MMA element signedness can be inferred.
- The conversion depends on complete value mappings. If an operation's operands were not converted earlier in topological order, the operation fails or is skipped.
- Generic GPU conversion records failures but does not necessarily stop immediately; NVGPU conversion fails hard on the first unhandled or failed operation.
- Loop rewriting changes `scf.for` signatures and `scf.yield` operands, so incorrect mapping can break loop-carried values.
- NVGPU ldmatrix selection depends on shared memory, inferred 128-bit tile width, and transpose constraints; otherwise the fallback emits many per-lane loads.
- `convertExtractStridedSlice` only supports limited slicing of register fragments and rejects 2-D fragment slicing.

## Test/build signals

Tests should cover preparation of all supported contraction map variants, transfer transpose folding through extension ops, generic GPU MMA load/compute/store, constants and broadcasts as MMA constants, elementwise MMA operations, loop-carried fragment values, and rejection of unsupported transfers. NVGPU tests should cover ldmatrix-compatible shared-memory reads, fallback non-ldmatrix reads, distributed stores, extract-strided-slice rewriting, `nvgpu.mma.sync` shape attributes, and failure diagnostics for unsupported slices.
