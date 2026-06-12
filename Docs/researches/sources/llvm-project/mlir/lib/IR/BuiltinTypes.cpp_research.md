# Research: sources/llvm-project/mlir/lib/IR/BuiltinTypes.cpp

## Purpose

`BuiltinTypes.cpp` implements the custom behavior for MLIR builtin types. It registers builtin type classes and defines verification, cloning, dense element conversion, memory-space handling, layout canonicalization, rank-reduction checks, and helper APIs for complex, integer, index, float, function, graph, opaque, vector, tensor, memref, unranked memref, tuple, and canonical strided layout types.

## Important APIs/data structures

- `BuiltinDialect::registerTypes()` installs TableGen-generated builtin type definitions.
- `ComplexType`, `IntegerType`, `IndexType`, and `FloatType` implement `DenseElementTypeInterface` conversion hooks.
- Float type classes map MLIR float types to LLVM `APFloat` semantics and support limited bitwidth scaling.
- `FunctionType` and `GraphType` expose input/result ranges and cloning with inserted or removed arguments/results.
- `OpaqueType::verify()` validates dialect namespace syntax for opaque type references.
- `VectorType`, `TensorType`, `RankedTensorType`, and `UnrankedTensorType` validate shaped element types and shape invariants.
- `BaseMemRefType`, `MemRefType`, and `UnrankedMemRefType` implement element, shape, layout, and memory-space APIs.
- `computeRankReductionMask()` and `isRankReducedType()` analyze rank-reduced shaped type compatibility.
- `makeCanonicalStridedLayoutExpr()` builds canonical linearized strided layout expressions.
- `TupleType` exposes nested type flattening and size queries.

## Control Flow

Type registration is driven by the builtin dialect initializer. Construction and parsing eventually route through generated storage classes, then custom verifiers in this file check semantic invariants. Complex types require integer or float elements and convert dense values as two adjacent element payloads. Integer and index types convert raw bits to `IntegerAttr` and back. Float types provide APFloat semantics used by dense attributes and bytecode.

Function and graph types manipulate input/result lists by copying selected segments and replacement ranges into new uniqued type instances. Vector and tensor verifiers check shape validity and allowed element types; tensors allow non-builtin dialect element types so dialects can impose their own constraints. Ranked tensors also delegate encoding verification to `VerifiableTensorEncoding`.

Memref construction normalizes empty layouts to identity affine maps and integer memory space zero to the default empty attribute. Verification checks element type, negative static sizes, layout compatibility, and supported memory-space attributes. Layout helpers compute strides and offsets, detect contiguous trailing dimensions, and canonicalize strided layouts back to identity when the affine map matches canonical layout semantics.

## Dependencies

The file depends on builtin attributes, builtin type interfaces, affine expressions/maps, tensor encoding interfaces, diagnostics, dialect utilities, type utilities, APInt/APFloat, checked arithmetic, and generated `BuiltinTypes.cpp.inc` plus `BuiltinTypeConstraints.cpp.inc`.

## Integration Points

Builtin types are used throughout MLIR IR construction, parsing, verification, conversion, canonicalization, and lowering. Dense attribute conversion relies on the dense element interface implementations here. `MemRefType` layout and memory-space behavior integrates with `StridedLayoutAttr` in `BuiltinAttributes.cpp`. Tensor encoding verification integrates with `TensorEncoding.cpp`. Bytecode scalar and dense decoding depends on the exact width/semantics APIs exposed by these types.

## Risks

Element type validation must balance builtin safety with dialect extensibility. Dense conversion must preserve exact bit widths, particularly for index and nonstandard floats. Memory-space normalization is compatibility-sensitive because older integer memory spaces are converted to attributes and default zero is dropped. Memref layout canonicalization can alter printed IR if stride/offset logic is wrong. Rank-reduction matching must treat dynamic dimensions carefully or reject valid slices and accept invalid ones.

## Test/build signals

Build signals include generated builtin type definitions and constraints compiling into `MLIRIR`. Tests should cover construction and verification of integer widths, complex elements, opaque dialect names, vector/tensor shapes, tensor encodings, memref layouts, memory spaces, rank-reduced shaped types, contiguous trailing dimension queries, and tuple flattening. Parser/printer and bytecode round trips for builtin types provide cross-file regression coverage.
