# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shape/IR/ShapeBase.td

## Purpose
Defines the Shape dialect metadata and core Shape dialect type definitions used by `ShapeOps.td`.

## Important APIs/data structures
- `ShapeDialect` declares dialect name `shape`, C++ namespace, dependent `arith` and `tensor` dialects, constant materializer, default type parser/printer, and operation attribute verification.
- Type definitions include `Shape_ShapeType`, `Shape_SizeType`, `Shape_ValueShapeType`, and `Shape_WitnessType`.
- Type constraints define extent tensors and unions such as shape-or-size, shape-or-extent-tensor, size-or-index, and any shape-or-size type.

## Control flow
TableGen consumes these definitions to generate Shape type and dialect declarations. Runtime code relies on the generated types and constraints for parsing, verification, and operation signatures.

## Dependencies
Depends on `AttrTypeBase.td` and `OpBase.td`.

## Integration points
`ShapeOps.td` imports this file to define operation operands/results and dialect membership. Shape transforms and helper APIs consume the generated type classes.

## Risks
Shape semantics include unknown and invalid states; operations must preserve error-propagation contracts consistently. Type constraint changes can invalidate many op definitions.

## Test/build signals
Generated type parser/printer tests and operation verifier tests validate these definitions. Dialect registration and constant materialization build tests are also relevant.
