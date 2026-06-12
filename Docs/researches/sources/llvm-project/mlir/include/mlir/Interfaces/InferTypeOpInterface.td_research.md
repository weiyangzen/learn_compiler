# Research: sources/llvm-project/mlir/include/mlir/Interfaces/InferTypeOpInterface.td

## Purpose
This TableGen file defines MLIR operation interfaces and traits for type, shaped-type, tensor-type, and ranked-shape reification inference. It enables ODS builders and verifiers to omit explicit result types when operations can infer them.

## Important APIs/Data Structures
Interfaces include `InferTypeOpInterface`, `InferShapedTypeOpInterface`, and `ReifyRankedShapedTypeOpInterface`. Important methods are `inferReturnTypes`, `refineReturnTypes`, `isCompatibleReturnTypes`, `inferReturnTypeComponents`, `reifyReturnTypeShapes`, `reifyResultShapes`, `reifyShapeOfResult`, and `reifyDimOfResult`. Trait groups include adaptor-based wrappers and tensor-type inference helpers.

## Control Flow
`inferReturnTypes` computes candidate result types from operands, attributes, properties, and regions. `refineReturnTypes` defaults to running inference and checking compatibility with existing result types. Shaped inference computes components, tensor traits convert components to tensor types, and reification methods emit or return values/op-fold-results representing result dimensions.

## Dependencies
The file includes `mlir/IR/OpBase.td` and references C++ types from `InferTypeOpInterface.h`, including `ValueShapeRange`, `ShapedTypeComponents`, and `ReifiedRankedShapedTypeDims`.

## Integration Points
ODS op definitions use these traits to auto-generate builders and verifiers. Dialect conversion can call reification methods with converted operands rather than reading possibly-invalid original operands directly. Shape inference and canonicalization rely on these interfaces for generic reasoning.

## Risks
Inference methods may run during partial verification, so implementations must validate assumptions and avoid deep reads of invalid IR. Default compatibility is strict equality unless overridden. Partial shaped components can be successful but incomplete, so consumers must handle unknown rank, null element type, or null attributes.

## Test/Build Signals
Tests should cover generated builders without explicit result types, verifier mismatch diagnostics, custom compatibility hooks, adaptor-based inference, tensor component conversion, reified shape generation, and invalid result/dimension errors. Build success depends on generated interface code and helper implementations.
