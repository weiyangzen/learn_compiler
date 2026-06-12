# Research: sources/llvm-project/mlir/lib/ExecutionEngine/SparseTensor/Storage.cpp

## Purpose
This file provides out-of-line definitions for `SparseTensorStorageBase`, especially default implementations for methods that are selectively specialized in templated sparse tensor storage classes. The defaults report type-parameter mismatches instead of being inlined everywhere.

## Important APIs/data structures
`SparseTensorStorageBase` stores dimension sizes, level sizes, level types, mapping vectors, a `MapRef`, and an `allDense` flag. The helper `isAllDense` classifies storage levels. Macro expansions generate default overloads for `getPositions`, `getCoordinates`, `getCoordinatesBuffer`, `getValues`, `lexInsert`, and `expInsert` over supported overhead/value types.

## Control Flow
The constructor copies caller-provided dimension, level, and mapping arrays into vectors, creates the `MapRef`, records whether all levels are dense, and asserts rank, size, and level-type validity. The default partial-specialization methods all route to `FATAL_PCV`, print the mismatched method/type name, and exit.

## Dependencies
The file depends on `mlir/ExecutionEngine/SparseTensor/Storage.h`, level-type predicates such as `isDenseLT`, `isCompressedLvl`, `isLooseCompressedLvl`, `isSingletonLvl`, and `isNOutOfMLvl`, plus macro families defining supported sparse tensor overhead and value types.

## Integration Points
Concrete `SparseTensorStorage<P,C,V>` instances inherit from this base and override the methods matching their position, coordinate, and value template parameters. `SparseTensorRuntime.cpp` calls through the base pointer and relies on these virtual/default definitions to catch calls made with the wrong runtime type.

## Risks
The constructor relies heavily on assertions; invalid metadata can pass in release builds and break storage invariants later. The default mismatch handlers terminate the process, so a type dispatch bug becomes a hard runtime failure. Any new level type or value/overhead type must be reflected in the predicates or macro families.

## Test/build signals
Build coverage comes from expanding all supported type macros without missing method declarations. Runtime tests should validate construction metadata, all-dense detection, supported level types, correct specialized method dispatch, and deliberate mismatch behavior in debug or failure-oriented tests.
