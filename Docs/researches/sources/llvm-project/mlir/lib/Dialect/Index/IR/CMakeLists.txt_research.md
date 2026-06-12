# Research: sources/llvm-project/mlir/lib/Dialect/Index/IR/CMakeLists.txt

## Purpose
Defines the `MLIRIndexDialect` library containing Index dialect attributes, dialect initialization, operations, and integer range inference implementations.

## Important APIs/data structures
The target compiles `IndexAttrs.cpp`, `IndexDialect.cpp`, `IndexOps.cpp`, and `InferIntRangeInterfaceImpls.cpp`, and depends on generated Index op includes.

## Control Flow
CMake builds the dialect library, wires tablegen dependencies, exposes public MLIR interface libraries, and adds the `Transforms` subdirectory.

## Dependencies
Public links include `MLIRDialect`, `MLIRIR`, `MLIRCastInterfaces`, `MLIRInferIntRangeCommon`, `MLIRInferIntRangeInterface`, `MLIRInferTypeOpInterface`, and `MLIRSideEffectInterfaces`.

## Integration Points
This target is consumed by dialect users, conversion passes, and integer range analysis that operate on `index.*` operations.

## Risks
The Index dialect depends on generated op declarations and multiple interfaces; missing dependencies can create build-order or link failures. New operation implementation files must be added here.

## Test/build signals
Build signals include generation of `MLIRIndexOpsIncGen`, successful library linkage, and downstream tests for Index folding, canonicalization, and range inference.
