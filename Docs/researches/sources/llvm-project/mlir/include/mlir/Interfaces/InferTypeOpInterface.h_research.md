# Research: sources/llvm-project/mlir/include/mlir/Interfaces/InferTypeOpInterface.h

## Purpose
This header defines C++ helper types and utilities for type and shape inference interfaces, then includes the generated declarations from `InferTypeOpInterface.td`. It provides common representation for inferred shaped-type components and reified result shapes.

## Important APIs/Data Structures
Key APIs include `reifyResultShapes`, `reifyShapeOfResult`, `reifyDimOfResult`, `ShapeAdaptor`, `ShapedTypeComponents`, `ValueShapeRange`, `detail::inferReturnTensorTypes`, `detail::verifyInferredResultTypes`, and `detail::reportFatalInferReturnTypesError`. It also defines `ReifiedRankedShapedTypeDims` and traits `InferTypeOpAdaptor`, `InferShapedTypeOpAdaptor`, and `InferTensorType`.

## Control Flow
Inference code can convert operand/value/type/attribute shape sources through `ShapeAdaptor` and `ValueShapeRange`, build `ShapedTypeComponents`, then generate result `Type`s or reified shape values. Verification helpers compare inferred result types against actual op result types for ops implementing the generated interface.

## Dependencies
The header includes MLIR attributes, builders, builtin types, locations, op definitions, support utilities, LLVM `PointerUnion`, and `SmallVector`. It depends on generated interface declarations and corresponding library implementations for non-inline helpers.

## Integration Points
ODS-generated builders, verifiers, shape inference passes, dialect conversion, and canonicalization use this header to infer or reify result types without explicit result types at construction sites.

## Risks
`ShapeAdaptor` can wrap several representations, so callers must check rank and validity before querying dimensions. `ValueShapeRange` warns that direct value types may be stale compared with refined shape mappings. Fatal inference reporting is available for builder failures, so bad inference implementations can become hard failures during construction.

## Test/Build Signals
Tests should cover shaped component construction, unranked/ranked behavior, value-to-shape mappings, tensor type construction from components, result-shape reification helpers, invalid result index/dimension handling, and verifier mismatch diagnostics.
