# Research: sources/llvm-project/mlir/include/mlir/IR/BuiltinTypes.h

## Purpose
`BuiltinTypes.h` declares public C++ APIs for builtin MLIR types. It layers hand-written wrappers and utilities around TableGen-generated type classes for tensors, memrefs, vectors, function-like types, integers, floats, tuples, none, and related builtin forms.

## Important APIs/Data Structures
`ValueSemantics` is a native type trait. `TensorType` is a common wrapper for ranked and unranked tensor types and provides element type, rank, shape, clone, and valid-element checks. `BaseMemRefType` is a common wrapper for ranked and unranked memrefs and also implements pointer-like semantics, memory-space access, and pointer clone support.

The generated include `BuiltinTypes.h.inc` supplies concrete builtin type classes. Hand-written builders include `MemRefType::Builder`, `RankedTensorType::Builder`, and `VectorType::Builder`, each retaining local references to arguments and exposing setters before implicit conversion to the final type. Utility APIs include `computeRankReductionMask`, `SliceVerificationResult`, `isRankReducedType`, `ScalableVectorType`, `FixedVectorType`, and canonical strided layout expression builders.

## Control Flow
Clients construct or clone concrete builtin types through generated static `get` methods, the common wrappers, or local builder classes. Ranked builder classes mutate shape, element type, encoding, layout, memory space, or scalable-dim metadata before conversion. Rank-reduction utilities compare original and reduced shapes and return either masks or structured failure codes. Canonical layout helpers synthesize affine expressions for contiguous memref layout.

## Dependencies
The header includes builtin attribute and type interfaces plus support ADT utilities. It includes `QuantStorageTypeInterface.h`, generated `BuiltinTypes.h.inc`, and generated type constraints. It depends on affine expressions/maps, memory layout attributes, shaped type interfaces, pointer-like interfaces, LLVM bit vectors, and MLIR context/type uniquing.

## Integration Points
Builtin types are consumed throughout operation verification, builders, parsers/printers, dense attributes, bytecode, data layout, memref/tensor/vector transformations, and shape inference. Memref layout uses `MemRefLayoutAttrInterface`; tensor and vector builders integrate with attributes such as tensor encoding and scalable-dim flags.

## Risks
Builder classes keep references to caller-owned arrays, so input lifetimes must outlive the builder. Shape helpers assert on invalid rank/dimension queries. Rank-reduction matching has special dynamic-dimension behavior controlled by `matchDynamic`. Memref element validity permits nested memrefs/vectors and custom interfaces, which affects verifier assumptions. Deprecated `getMemorySpaceAsInt` should not be extended.

## Test/Build Signals
Build signals include generation of builtin type classes and type constraints. Tests should cover tensor/memref/vector cloning, builder setters and dimension edits, valid/invalid element types, memory-space preservation, scalable versus fixed vector classof checks, rank-reduction mask and verification results, canonical strided layout expressions for static and dynamic shapes, and parse/print/bytecode round trips for generated builtin types.
