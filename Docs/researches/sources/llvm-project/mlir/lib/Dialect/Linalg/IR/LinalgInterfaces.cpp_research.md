# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/IR/LinalgInterfaces.cpp

## Purpose

`LinalgInterfaces.cpp` implements utility logic and verification for Linalg interfaces. It recognizes common structured-operation shapes such as copy, fill, broadcast, transpose, elementwise, contraction, and convolution; provides shape/range helpers for `LinalgOp`; and verifies the structured-op interface contract.

## Important APIs/data structures

- Generated interface definitions are included from `LinalgInterfaces.cpp.inc`.
- `canOpOperandsBeDroppedImpl()` checks whether remaining indexing maps still define an invertible loop-to-shape relation.
- Recognition helpers include `isaCopyOpInterface()`, `isaFillOpInterface()`, `isaBroadcastOpInterface()`, `isaTransposeOpInterface()`, `isaElemwiseSingleUnaryOpInterface()`, and `isaElemwiseSingleBinaryOpInterface()`.
- Contraction utilities include `isContractionBody()`, `inferContractionDims()`, `isContractionInterfaceImpl()`, `getMatchContractionMessage()`, and `verifyContractionInterface()`.
- Convolution utilities include `ConvAccessExprWalker`, `inferConvolutionDims()`, `isConvolutionInterfaceImpl()`, `getMatchConvolutionMessage()`, and `verifyConvolutionInterface()`.
- Fill verification is implemented through `isFillInterfaceImpl()` and `verifyFillInterface()`.
- `LinalgOp` helpers include `createFlatListOfOperandDims()`, `createFlatListOfOperandStaticDims()`, `createLoopRanges()`, `reifyResultShapes()`, and `getIndexingMapIndex()`.
- `verifyStructuredOpInterface()` enforces common Linalg structured-op invariants.

## Control Flow

The simple recognizers first check structural constraints such as all-parallel loops, one input/one output, identity or permutation indexing maps, single-yield bodies, and whether payloads use inputs or inits. Fill recognition accepts either an inlined constant yielded from the body or an external scalar input. Broadcast and transpose recognizers derive dimension lists from indexing maps.

Contraction recognition verifies two inputs, one output, at least one reduction loop, projected-permutation maps, and an add/mul-style body modulo side-effect-free unary casts. It then infers batch, `m`, `n`, and `k` dimensions from operand indexing maps and iterator types.

Convolution recognition walks the input indexing map with `ConvAccessExprWalker`, classifies convolved and unconvolved dimensions, checks filter/output projected permutations, validates iterator kinds for output and non-output dimensions, and infers batch, output-image, output-channel, filter-loop, input-channel, depth, stride, and dilation dimensions.

Structured-op verification checks pure tensor or pure buffer semantics, validates dynamic indexing-map attributes, runs delayed `IndexingMapOpInterface` verification, checks indexing-map domain size against loop count, requires a non-null shape-to-loops map, enforces one region with one block, and verifies block argument types against corresponding operand element types.

## Dependencies

The file depends on Affine, Arith, Complex, and Linalg dialect APIs; arith utilities; affine expression visitors; builtin type interfaces; type utilities; memory-effect interfaces; and LLVM set/vector helpers. It also relies on destination-style and indexing-map interfaces exposed through Linalg operation wrappers.

## Integration Points

These helpers are used by Linalg op verifiers, canonicalizations, transformations, vectorization, tiling, fusion, and named-op generalization/specialization paths. Dimension inference results feed optimization logic that treats generic operations as contractions or convolutions even when they are not named ops.

## Risks

The recognizers intentionally encode conservative structural patterns; valid mathematical operations can be missed if their bodies or maps do not match the expected forms. Conversely, relaxing map or body checks can misclassify operations and lead to incorrect transformations. Shape reification composes affine maps and must avoid deriving result dimensions from output dimensions unless necessary. Interface verification assumes block arguments correspond to operands in order, so changes to region conventions require coordinated updates.

## Test/build signals

Build signals include successful compilation with generated interface code and all dependent dialect/interface libraries. Test signals include positive and negative recognition for copy/fill/broadcast/transpose/elementwise ops, contraction and convolution dimension inference, verifier diagnostics for malformed structured ops, result-shape reification for dynamic/static shapes, loop range construction, and operand-dropping legality checks.
