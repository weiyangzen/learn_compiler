# Research: sources/llvm-project/mlir/lib/Dialect/Func/IR/CMakeLists.txt

## Purpose
This CMake file defines the core Func dialect library.

## Important APIs/data structures
The target is `MLIRFuncDialect`, built from `FuncOps.cpp` and generated dependency `MLIRFuncOpsIncGen`.

## Control flow
CMake declares the source, public header directory, generated op dependency, and public interface libraries needed by Func ops.

## Dependencies
The target links `MLIRCallInterfaces`, `MLIRControlFlowInterfaces`, `MLIRFunctionInterfaces`, `MLIRInferTypeOpInterface`, `MLIRIR`, and `MLIRSideEffectInterfaces`.

## Integration points
Other MLIR dialects, conversions, and passes link `MLIRFuncDialect` for standard function, call, constant function pointer, indirect call, and return operations.

## Risks
Generated op dependency and interface link libraries must track Func TableGen definitions and C++ promised interfaces. Missing links can break component builds.

## Test/build signals
Successful build of `MLIRFuncDialect` validates generated op declarations. Func op parser/verifier/canonicalizer tests exercise this target.
