# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/TransformOps/GPUHeuristics.h

## Purpose
This header defines GPU mapping helper data structures used by Linalg transform ops, especially heuristics for mapping copies or pads to GPU threads.

## Important APIs/Data Structures
`mlir::transform::gpu::MappingInfo` holds `numThreads` and matching `threadMapping` attributes. `CopyMappingInfo` extends it with a `Status` enum (`Success`, `RequiresPredication`, `Invalid`), a constructor that infers mapping for copy sizes, `vectorSize`, `smallestBoundingTileSizes`, and a `status` field that callers must inspect.

Private helpers include `maxContiguousElementsToTransfer`, `inferNumThreads`, and `inferNumThreadsImpl`. The public static constant `kMaxVectorLoadBitWidth` is 128 bits. The class supports `print`, `dump`, and `operator<<`.

## Control Flow
Callers construct `CopyMappingInfo` with an MLIR context, total thread count, desired bit alignment, copy shape, predication preference, and elemental bitwidth. The constructor computes vector width, thread distribution, mapping attributes, and status. Transform implementations then either apply mapping using the computed fields or reject/adjust the transform based on `status`.

## Dependencies
The header depends on MLIR attributes and context types. It uses LLVM/MLIR support types such as `SmallVector`, `ArrayRef`, `Attribute`, `raw_ostream`, and `LLVM_DUMP_METHOD`.

## Integration Points
This API is tied to `structured.gpu.map_copy_to_threads` in `LinalgTransformOps.td`. It also intersects with GPU codegen decisions around `scf.forall`, thread mapping attributes, vectorized transfers, and possible `cp.async` alignment constraints.

## Risks
Heuristics encode hardware assumptions, including 128-bit maximum vector loads and alignment approximations. Bad status handling can produce invalid mappings or performance regressions. Predication choices affect pipelining and epilogue generation. Shape, alignment, and bitwidth edge cases need careful test coverage.

## Test/Build Signals
Build signals come from compiling users of the constructor and print helpers. Functional tests should cover successful mappings, predicated mappings, invalid oversized copies, different elemental bitwidths, and transform IR that maps copy/pad ops to `scf.forall` with expected thread attributes.
