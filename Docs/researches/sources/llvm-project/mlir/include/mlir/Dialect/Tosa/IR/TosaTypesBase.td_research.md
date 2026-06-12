# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tosa/IR/TosaTypesBase.td

## Purpose
Defines shared TOSA TableGen type constraints, tensor constraints, quantized type predicates, shape type definitions, and attribute constraints used by TOSA operation definitions.

## Important APIs/Data Structures
`Tosa_Type` is the base for dialect-specific types. `Tosa_QuantizedType` matches MLIR quantized types by storage width and signedness. Integer aliases include `Tosa_Int4`, `Tosa_Int8`, `Tosa_Int16`, `Tosa_Int32`, and `Tosa_Int64`; broader unions include `Tosa_Int`, `Tosa_QuantizedInt`, `Tosa_AnyNumber`, `Tosa_MXFPNumber`, and `Tosa_MXFPScaleNumber`.

Tensor constraints include `TosaTensorOf`, `TosaRankedTensorOf`, `TosaUnrankedTensorOf`, rank-specific tensor types, scalar-tensor constraints, index tensors, MXFP data/scale tensors, and tensor-at-least-rank-one constraints. `Tosa_MXInt8` is a custom TOSA type for OCP-MX style int8. `Tosa_Shape` defines `!tosa.shape<rank>` with generated verification. Attribute constraints include fixed-size dense arrays, integer/float attributes, tensor type attributes, and buffer/tuple buffer constraints.

## Control Flow
There is no runtime control flow. TableGen predicates generate verifier and constraint code used when parsing/verifying TOSA operations. Shape type verification is declared through `genVerifyDecl`.

## Dependencies
It includes MLIR attribute/type and op base TableGen files plus `TosaOpBase.td`. Predicate code references MLIR C++ APIs such as `RankedTensorType`, `QuantizedType`, and `shapeType`.

## Integration Points
All TOSA op files use these constraints for operands, results, and attributes. The generated C++ type declarations and verifier hooks integrate with `TosaOps.h`, operation verification, profile validation, lowering utilities, and shape inference.

## Risks
Type constraints are foundational. Relaxing or tightening tensor predicates can admit non-conformant IR or reject legal frontend output. The file intentionally permits some non-standard experimentation, relying on validation passes for strict conformance. Unranked tensors are allowed broadly, so downstream shape propagation must eliminate or handle them before strict backend lowering.

## Test/Build Signals
Build signals include TableGen type generation and generated verifier compilation. Behavioral signals include TOSA op verifier tests, type parser/printer tests for `!tosa.shape` and `!tosa.mxint8`, and validation tests for ranked, unranked, zero-dimension, scalar, quantized, and MXFP tensors.
