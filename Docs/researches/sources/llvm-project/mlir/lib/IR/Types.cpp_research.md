# Research: sources/llvm-project/mlir/lib/IR/Types.cpp

## Purpose
This file implements core MLIR `Type` convenience predicates and `AbstractType` sub-element dispatch helpers. It is part of the IR layer and centralizes common type classification queries used by dialect verifiers, parsers, printers, and transformations.

## Important APIs/data structures
`AbstractType::walkImmediateSubElements` and `replaceImmediateSubElements` forward to callback pointers installed by concrete type definitions. `Type::getContext` reaches the owning dialect context. Predicate APIs include `isBF16`, `isF16`, `isTF32`, `isFloat(width)`, integer signedness helpers, `isIntOrIndexOrFloat`, and `getIntOrFloatBitWidth`.

## Control Flow
Most methods are shallow wrappers around `llvm::isa` or `llvm::dyn_cast`. Width-sensitive helpers cast to `FloatType` or `IntegerType`, compare bitwidth/signness, and return false on mismatch. `getIntOrFloatBitWidth` asserts the caller has already limited input to integer or float.

## Dependencies
It depends on `mlir/IR/BuiltinTypes.h`, `mlir/IR/Dialect.h`, and LLVM casting utilities. The concrete type classes are provided by MLIR builtins and dialect-owned type storage.

## Integration Points
These predicates are the common contract for code that wants to avoid explicit `isa<IntegerType>` and `isa<FloatType>` spelling. The sub-element hooks integrate with generic attribute/type walking and replacement infrastructure.

## Risks
`getIntOrFloatBitWidth` is assertion-protected, not error-returning, so invalid caller assumptions become debug failures or undefined release behavior. Adding new builtin numeric families requires updating predicate coverage if they should be recognized here.

## Test/build signals
Coverage usually comes from MLIR IR unit tests, dialect verifier tests, and any build target that compiles `MLIRIR`. Failures appear as compile errors for type API drift or as verifier/parser regressions when predicates misclassify types.
