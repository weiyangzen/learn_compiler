# Research: sources/llvm-project/mlir/include/mlir/IR/TypeUtilities.h

## Purpose
Declares generic helper functions and iterators for querying MLIR types, element types, tuple flattening, opaque type matching, and shape compatibility.

## Important APIs and Data Structures
APIs include `getElementTypeOrSelf` overloads for `Type`, `Attribute`, and `Value`; `getFlattenedTypes`; `isOpaqueTypeWithName`; `verifyCompatibleShape`, `verifyCompatibleShapes`, and `verifyCompatibleDims`; `insertTypesInto`; and `filterTypesOut`. `OperandElementTypeIterator` and `ResultElementTypeIterator` map operands/results to shaped element types.

## Control Flow
Shape verification compares ranks and dimensions, treating dynamic dimensions as compatible. Insert/filter helpers return the original range when unchanged or populate caller-provided storage when a new range is needed. Iterators lazily map values to element types while traversing operation operands or results.

## Dependencies
Depends on `Operation.h`, `Type`, `TypeRange`, `TupleType`, `Value`, and LLVM STL extras.

## Integration Points
Used by verifiers, canonicalization patterns, type inference, and generated operation code that needs shape-compatible checks without depending on concrete shaped type classes everywhere.

## Risks
Element type helpers return the input type for non-shaped values, so callers must distinguish scalar and shaped cases when needed. Shape compatibility ignores element types by design, which can be too permissive for some dialect invariants.

## Test and Build Signals
Tests should cover scalar/scalar, ranked/unranked, dynamic/static dimensions, mismatched ranks, tuple flattening, insertion/removal with storage reuse, and operand/result element iterators.
