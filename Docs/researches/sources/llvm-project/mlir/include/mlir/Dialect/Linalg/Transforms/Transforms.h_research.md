# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/Transforms/Transforms.h

## Purpose
This header is the public transformation surface for the MLIR Linalg dialect. It declares configuration objects, functional transformation APIs, rewrite patterns, and pattern-population entry points for bufferization, tiling, fusion, padding, promotion, vectorization, loop lowering, reductions, packing, convolution rewrites, and cleanup canonicalizations.

## Important APIs/data structures
Important option structs include `BufferizeToAllocationOptions`, `LinalgTilingOptions`, `LinalgTilingAndFusionOptions`, `LinalgPaddingOptions`, `PadTilingInterfaceOptions`, `LinalgPromotionOptions`, `SplitReductionOptions`, `ControlDropUnitDims`, `GenericOpSpecializationOptions`, and `BlockPackMatmulOptions`. Result structs include `DropUnitDimsResult`, `ElementwiseOpFusionResult`, `PadTilingInterfaceResult`, `TiledLinalgOp`, `PromotionInfo`, `VectorizationResult`, `ForallReductionTilingResult`, `SplitReductionResult`, `CollapseResult`, `LowerPackResult`, `LowerUnPackOpResult`, `PackResult`, and `PackTransposeResult`. Callback typedefs such as `TileSizeComputationFunction`, `ControlFusionFn`, `ControlPropagationFn`, `ControlSplitReductionFn`, and allocation/copy callbacks make transformation policy injectable.

## Control flow
The file exposes transformations as direct calls returning `LogicalResult`, `FailureOr<T>`, values, or replacement structs. Typical flows are: configure options, check preconditions, call a transformation such as `tileLinalgOp`, `rewriteAsPaddedOp`, `vectorize`, `splitReduction`, or `pack`, then run relevant populate functions for cleanup. Pattern classes wrap these APIs for greedy or pass-driven rewrite pipelines, while population functions assemble reusable pattern sets.

## Dependencies
The declarations depend on Linalg IR ops and interfaces, tensor/memref/vector/scf/affine/gpu-related operations, bufferization state, destination-style interfaces, tiling interfaces, affine maps, `DataLayout`, and MLIR rewrite infrastructure. It also depends on helper utilities declared in the Linalg utils header.

## Integration points
Passes and downstream dialect conversions include this header to build Linalg lowering pipelines. Integration points include bufferization (`bufferizeToAllocation`), tiling and fusion, tensor padding and packing, GPU memory promotion callbacks, vector lowering, loop lowering to `scf` or `affine`, convolution lowering to img2col or Winograd forms, and pattern-population functions consumed by pass implementations.

## Risks
Many APIs encode non-trivial preconditions in comments rather than type constraints. Incorrect tile sizes, permutation vectors, padding dimensions, reassociation groups, or callback behavior can produce invalid IR or failed rewrites. Some functions are documented as unsuitable for greedy drivers because they may leave dead intermediate IR when aborted. Bufferization and promotion callbacks also carry memory-space, copy, and deallocation risks.

## Test/build signals
Build coverage comes from compiling users of the declared APIs and generated Linalg op headers. Functional signals should include MLIR rewrite tests for tiling, fusion, vectorization, padding, packing/unpacking, split reductions, convolution rewrites, and bufferization allocation behavior, plus negative tests for invalid permutations, unsupported maps, and failed preconditions.
