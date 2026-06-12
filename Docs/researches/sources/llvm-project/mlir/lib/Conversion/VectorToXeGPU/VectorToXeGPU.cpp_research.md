# Research: sources/llvm-project/mlir/lib/Conversion/VectorToXeGPU/VectorToXeGPU.cpp

## Purpose

This file lowers selected Vector dialect operations to Intel XeGPU dialect operations. It targets vector transfers, vector loads/stores, gather/scatter operations, and matrix contractions, producing XeGPU block, gather/scatter, matrix, descriptor, and DPAS operations.

## Important APIs/data structures

- `populateVectorToXeGPUConversionPatterns` registers all conversion rewrite patterns in this file.
- `ConvertVectorToXeGPUPass` applies these patterns greedily and also registers vector-to-MMA preparation patterns.
- `storeLoadPreconditions` validates 1-D or 2-D vector shapes and scalar integer/float element types.
- `transferPreconditions` rejects masked transfers, non-memref sources, non-contiguous innermost layouts, unsupported boundary checks, and unsupported permutation maps.
- `createNdDescriptor` creates `xegpu.create_nd_desc`, either directly for static memrefs or from extracted strided metadata for dynamic memrefs.
- `computeMemrefMeta`, `computeOffsets`, `convertMemrefAndOffsetsToTargetRank`, and `memrefToIndexPtr` build the metadata, byte/element offsets, subviews, and base pointers needed by XeGPU ops.
- Pattern classes include `TransferReadLowering`, `TransferWriteLowering`, `GatherLowering`, `ScatterLowering`, `LoadLowering`, `StoreLowering`, and `ContractionLowering`.

## Control Flow

The pass populates rewrite patterns and applies them greedily. Transfer reads and writes first pass semantic preconditions. Shared local memory transfers are routed to `xegpu.create_mem_desc` plus `xegpu.load_matrix` or `xegpu.store_matrix`, currently for 2-D identity-map cases. Non-shared transfers are chip-dependent: for chips without 2-D block support, or vectors with rank greater than 2, transfers lower to gather/scatter using computed per-element offsets and a flattened base pointer. Supported 2-D cases lower to `xegpu.load_nd` or `xegpu.store_nd` through an N-D tensor descriptor.

For transposed transfer reads, the descriptor shape swaps the last two dimensions, the load uses that shape, and a `vector.transpose` restores the requested result layout. Out-of-bounds block reads are accepted only when padding is zero. Transfer writes require an identity permutation map for block lowering.

`vector.gather` and `vector.scatter` lower to `xegpu.load_gather` and `xegpu.store_scatter`; gathers also use `arith.select` to merge masked-off lanes with passthrough values. Plain `vector.load` and `vector.store` lower to N-D block load/store descriptors. `vector.contract` lowers to `xegpu.dpas` when it is a row-major matrix multiply with ADD combining kind and 2-D lhs/rhs/accumulator vectors.

## Dependencies

The file depends on Vector IR, Vector-to-GPU preparation patterns, Arith, MemRef, XeGPU IR and XeGPU utilities, indexing and structured op utilities, generated pass declarations, and the greedy rewrite driver. It relies on XeGPU utilities for shared-memory detection, chip-string lookup, and row-major matmul validation.

## Integration Points

- This conversion is an intermediate stage before XeGPU-to-XeVM lowering.
- `populateVectorToXeGPUConversionPatterns` can be used by custom pipelines without instantiating the pass.
- The pass integrates with MMA preparation from VectorToGPU so contractions can reach XeGPU DPAS forms.
- Generated XeGPU ops include tensor descriptors and memory descriptors consumed by the XeGPU-to-XeVM conversion.

## Risks

- Masked vector transfers are rejected, while gather/scatter masks are supported.
- Chip handling uses string checks for `"pvc"`, `"bmg"`, and `"cri"` with TODOs for proper uArch capability checks.
- Dynamic memref metadata and offset computation are complex and sensitive to layout, rank, permutation maps, and element bit width.
- SLM support is narrower than global support: only 2-D load/store matrix forms are accepted and transpose/out-of-bounds cases are rejected.
- Scattered fallback currently rejects out-of-bounds transfers.
- `createNdDescriptor` assumes scalar integer/float memref element types for byte-size computations.

## Test/build signals

Useful tests should cover static and dynamic memrefs, global and SLM memory, rank-reduced subview generation, transpose reads, boundary-check descriptors, gather/scatter offset linearization, chip-dependent fallback, and contraction-to-DPAS lowering. Build signals include successful linkage with XeGPU dialect utilities and VectorToGPU preparation patterns.
