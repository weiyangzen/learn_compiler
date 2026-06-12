# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/IR/LinalgInterfaces.h

## Purpose
Declares hand-written helpers and generated interface includes for reasoning about Linalg structured operations, contractions, convolutions, and semantic equivalence to common Linalg ops.

## Important APIs/data structures
- `ContractionDimensions` groups batch, `m`, `n`, and `k` loop positions.
- `ConvolutionDimensions` groups batch, output image/channel, filter loop, input channel, depth, strides, and dilations.
- `inferContractionDims`, `inferConvolutionDims`, `isaContractionOpInterface`, `isaConvolutionOpInterface`, `isaCopyOpInterface`, `isaBroadcastOpInterface`, `isaTransposeOpInterface`, `isaElemwiseSingleUnaryOpInterface`, `isaElemwiseSingleBinaryOpInterface`, and `isaFillOpInterface` provide semantic classifiers.
- `detail::isContractionBody` checks region body shape against a multiply/reduce-like pair predicate.
- Detail verification APIs validate contraction, convolution, fill, and structured op interface invariants.
- Includes generated `LinalgStructuredOps.h.inc`, `LinalgInterfaces.h.inc`, and `RelayoutOpInterface.h.inc`.

## Control flow
Callers pass a `LinalgOp`, `GenericOp`, affine map list, or operation to classifier functions. The functions inspect indexing maps, iterator semantics, operand/body structure, and region contents to infer dimension roles or semantic equivalence. Detail functions return match result enums and messages used by interface verifiers.

## Dependencies
Includes structured ops utilities, affine maps, builtin types, IR mapping, implicit builders, op definitions, destination-style, indexing-map, infer-type, view-like interfaces, and raw ostream extras.

## Integration points
This header is central to transformations and verifiers that need shape/semantic knowledge of Linalg ops. Generated structured op declarations and interface declarations are included at the end so clients get both hand-written analysis helpers and ODS-generated interfaces.

## Risks
Semantic classifiers are heuristic and depend on indexing-map/body conventions; accepting too much can misclassify generic ops, while accepting too little can miss valid transformations. Contraction/convolution dimension ordering is part of the API contract. Diagnostic streams default to `thread_safe_nulls`, so callers must provide streams when they need detailed failure reasons.

## Test/build signals
Build signals are successful generation of Linalg interface include fragments and compilation of users. Tests should cover positive and negative cases for contraction, convolution, copy, broadcast, transpose, fill, and elementwise generic detection, including custom indexing maps and invalid bodies.
