# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/IR/LinalgInterfaces.td

## Purpose

`LinalgInterfaces.td` declares the core MLIR operation interfaces used by the Linalg dialect. It gives generated C++ operations a shared contract for structured Linalg behavior, contraction recognition, convolution recognition, fill semantics, and aggregate-op decomposition.

The file is declarative TableGen. It does not implement the full algorithms itself; instead, it defines interface methods, default method bodies, verifier hooks, and extra declarations that are emitted into generated interface headers and connected to C++ definitions elsewhere.

## Important APIs and Data Structures

- `LinalgContractionOpInterface` models contraction-like structured ops. It exposes `lhs()`, `rhs()`, and layout recognizers such as `isRowMajorMatmul()`, `isColumnMajorMatmul()`, `isRowMajorBatchMatmul()`, `isVecmat()`, `isBatchVecmat()`, `isMatvec()`, and `isBatchMatvec()`.
- `LinalgConvolutionOpInterface` models convolution-like ops. It defines default `image()` and `filter()` accessors and validates convolution indexing-map structure through `detail::verifyConvolutionInterface`.
- `LinalgFillOpInterface` models fill-like ops. It provides `value()`, `output()`, and `result()` accessors and verifies the scalar-value plus one-output contract.
- `LinalgStructuredInterface`, generated as `LinalgOp`, is the central structured-op interface. It requires `DestinationStyleOpInterface` and `IndexingMapOpInterface`, and exposes loop, operand, block-argument, indexing-map, shape, and generalization helpers.
- `AggregatedOpInterface` exposes `decomposeOperation(OpBuilder &)` for operations that lower into simpler Linalg operations.

Important structured-interface methods include `getNumParallelLoops()`, `isAllParallelLoops()`, `getParallelDims()`, `getNumReductionLoops()`, `getReductionDims()`, `getNumLoops()`, `hasSingleReductionLoop()`, `payloadUsesValueFromOperand()`, `isSingleInputOutput()`, `isInitTensor()`, `getRank()`, `getRegionInputArgs()`, `getRegionOutputArgs()`, `getMatchingBlockArgument()`, `getMatchingOpOperand()`, `getIndexingMapMatchingResult()`, `getMatchingYieldValue()`, `getBlock()`, `getIteratorTypesArray()`, `hasDynamicIndexingMaps()`, `verifyIndexingMapRequiredAttributes()`, `hasDynamicShape()`, `getLibraryCallName()`, `hasIndexSemantics()`, `getOpOperandsMatchingBBargs()`, `mapIterationSpaceDimToOperandDim()`, `mapIterationSpaceDimToAllOperandDims()`, `hasUserDefinedMaps()`, `canOpOperandsBeDropped()`, `getShape()`, `getRegionBuilder()`, and `hasOnlyProjectedPermutations()`.

The extra declarations on `LinalgStructuredInterface` add generated-class hooks for loop range creation and shape reification: `createFlatListOfOperandDims`, `createFlatListOfOperandStaticDims`, `createLoopRanges`, `reifyResultShapes`, and `getIndexingMapIndex`.

## Control Flow

Verification flows through interface-specific TableGen hooks. Contraction, convolution, fill, and structured interfaces delegate to `detail::verifyContractionInterface`, `detail::verifyConvolutionInterface`, `detail::verifyFillInterface`, and `detail::verifyStructuredOpInterface`. The contraction and structured interfaces enable region-aware verification, so their contracts include the payload region, not only attributes and operands.

Loop classification reads the concrete operation's iterator types and counts or locates `parallel` and `reduction` dimensions. Operand-to-region flow is positional: DPS input operands map to the first block arguments, DPS init operands map to trailing block arguments, and yielded values map back to output operands by subtracting the number of DPS inputs from the operand number.

Indexing-map flow is also positional. Result indexing maps are found after input maps, `mapIterationSpaceDimToOperandDim` scans projected permutation maps for a dimension expression, and `mapIterationSpaceDimToAllOperandDims` collects all matches. Shape flow treats vectors as scalar element values for interface purposes, while ranked tensors and memrefs expose rank and shape.

Aggregate decomposition is intentionally a late hook: `decomposeOperation` defaults to failure/no result and must be implemented by aggregate ops that can replace themselves with simpler operations.

## Dependencies

The file includes `DestinationStyleOpInterface.td`, `IndexingMapOpInterface.td`, and `OpBase.td`. Its method bodies depend on MLIR IR concepts such as `Value`, `OpOperand`, `OpResult`, `BlockArgument`, `Block`, `AffineMap`, `AffineMapAttr`, `ShapedType`, `MemRefType`, `RankedTensorType`, `VectorType`, `Range`, `OpFoldResult`, `ReifiedRankedShapedTypeDims`, `ImplicitLocOpBuilder`, `NamedAttribute`, and `LogicalResult`.

It also depends on Linalg and utility symbols referenced from generated C++: `utils::IteratorType`, `findPositionsOfType`, `detail::canOpOperandsBeDroppedImpl`, `mlir::isRowMajorMatmul`, `mlir::isColumnMajorMatmul`, `mlir::isRowMajorBatchMatmul`, `mlir::isVecmat`, `mlir::isBatchVecmat`, `mlir::isMatvec`, and `mlir::isBatchMatvec`.

## Integration Points

Named and generic Linalg operations use this file to present a uniform transformation surface. Tiling, fusion, vectorization, generalization, lowering to loops, lowering to library calls, and shape reification can query `LinalgOp` methods instead of hard-coding each operation class.

The contraction and convolution interfaces are specialized integration points for pattern matching and vectorization. The contraction interface documents the reduction and multiply-add structure that vector lowering can turn into `vector.contract`. The convolution interface documents the affine expression shape that convolution transforms can reason about, including stride and dilation symbols.

`LinalgFillOpInterface` integrates generated `fill`-like named ops with canonicalization and destination-style code. `AggregatedOpInterface` integrates high-level aggregate operations, such as those declared in `LinalgOps.td`, with decompositions into smaller structured ops.

## Risks

The positional assumptions are strict. If an operation's operand order, block argument order, indexing-map order, or yield order diverges from the interface defaults, the operation must override the relevant method or verification and transformations can silently use the wrong value.

`getIteratorTypesArray()` assumes an `iterator_types` attribute by default. Operations with inferred or dynamic iterator types must override it or loop classification will be wrong.

`payloadUsesValueFromOperand()` treats a block-argument use as evidence that an output is read-write. Incorrect region construction can cause transformations to read uninitialized write-only destinations or drop necessary init values.

Dynamic indexing maps and user-defined maps default to false. Operations with attribute-dependent maps must override `hasDynamicIndexingMaps`, `verifyIndexingMapRequiredAttributes`, and related accessors so verification and transformations see the real indexing semantics.

## Test and Build Signals

Useful build signals are successful TableGen generation of Linalg interface headers, successful compilation of concrete Linalg ops that declare these interfaces, and no missing definitions for extra class declarations or verifier hooks.

Useful test signals include parser/verifier tests for contraction, convolution, fill, and structured ops; transformation tests that call `LinalgOp` loop and operand mapping methods; shape reification tests for ranked tensors and memrefs; and negative tests where invalid indexing maps, region payloads, or iterator types are rejected. Vectorization and tiling tests for matmul, batch matmul, matvec, vecmat, convolution, pooling, and fill operations are indirect but important coverage for these contracts.
