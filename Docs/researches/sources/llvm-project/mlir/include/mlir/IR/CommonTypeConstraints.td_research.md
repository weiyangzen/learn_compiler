# Research: sources/llvm-project/mlir/include/mlir/IR/CommonTypeConstraints.td

## Purpose
`CommonTypeConstraints.td` defines reusable ODS/TableGen constraints for MLIR types. It gives dialects a common vocabulary for scalar, vector, tensor, memref, tuple, shaped, and type-like container requirements.

## Important APIs/Data Structures
- `Type` is the base type constraint, carrying a predicate, summary, C++ type, and optional generated function name.
- `TypeAlias`, `DialectType`, `Variadic`, `VariadicOfVariadic`, `Optional`, `BuildableType`, and `SameBuildabilityAs` model ODS type usage and generated builder behavior.
- Predicate defs identify vectors, tensors, memrefs, shaped types, tuple types, value semantics, rank, static shape, scalable dimensions, and rank/length/shape refinements.
- Scalar constraints cover `AnyType`, `NoneType`, integer families (`AnyInteger`, `AnyI*`, `I*`, `SI*`, `UI*`), `Index`, float families (`AnyFloat`, `F*`, `BF16`, `TF32`, low-bit float formats), complex types, opaque types, function types, and graph types.
- Container constraints cover `ContainerType`, `ShapedContainerType`, vector constraints, tensor constraints, memref constraints, tuple constraints, and mixed tensor-or-memref constraints.
- Like-type constraints include `BoolLike`, `SignlessIntegerLike`, `SignlessIntegerOrIndexLike`, `FloatLike`, `SignlessIntegerOrFloatLike`, and `SignlessIntegerOrIndexOrFloatLike`.

## Control Flow
The file composes predicates into increasingly specific type constraints. Base predicates classify C++ type classes, container constraints substitute element-type predicates into element accessors, and shaped constraints add rank/static-shape/dimension predicates. ODS consumes these records to generate operation verifiers, builders, matcher code, and constraint helper declarations.

## Dependencies
- Includes `Constraints.td` and `DialectBase.td`.
- C++ predicate snippets reference MLIR classes such as `VectorType`, `FixedVectorType`, `TensorType`, `MemRefType`, `UnrankedMemRefType`, `UnrankedTensorType`, `RankedTensorType`, `BaseMemRefType`, `ShapedType`, `TupleType`, `IntegerType`, `IndexType`, `FloatType`, `ComplexType`, `FunctionType`, and `GraphType`.
- Some constraints expect helper functions such as `getFlattenedTypes` and builder calls for buildable builtin types.

## Integration Points
- Operation operands/results use these constraints for generated verification and diagnostics.
- Attribute constraints import this file to define typed attributes and type attributes.
- Builtin type definitions import this file and define generated builtin type constraint helpers.
- Vector, tensor, and memref dialect operations rely on rank, shape, scalable-dimension, and element-type constraints from this file.

## Risks
- Some vector predicates intentionally exclude 0-D vectors while parallel "any rank" predicates allow them; choosing the wrong record changes IR validity.
- Shape and rank predicates cast to shaped/vector types, so they must only be composed after a predicate that guarantees the container kind.
- Buildable type metadata is separate from the type constraint hierarchy, so constraints that look compatible may not be usable in generated builders.
- Like-type constraints depend on the `ValueSemantics` trait; container types missing that trait will not satisfy them even if their elements match.
- Summary strings are used in generated diagnostics and can become misleading if predicates are changed without updating text.

## Test/Build Signals
- Generated op verifier code and type constraint helper generation are the primary build signals.
- Tests should include scalar, vector, tensor, memref, tuple, optional, variadic, and shaped/rank-specific operand/result constraints.
- Compile failures in generated ODS code often expose malformed predicate composition or missing C++ helper APIs.
