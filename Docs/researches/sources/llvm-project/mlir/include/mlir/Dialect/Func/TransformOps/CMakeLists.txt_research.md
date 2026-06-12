# Research: sources/llvm-project/mlir/include/mlir/Dialect/Func/TransformOps/CMakeLists.txt

## Purpose
Defines TableGen generation for Transform dialect operations that manipulate Func dialect constructs.

## Important APIs/Data Structures
Uses `LLVM_TARGET_DEFINITIONS FuncTransformOps.td`, `mlir_tablegen` for `FuncTransformOps.h.inc` and `.cpp.inc`, target `MLIRFuncTransformOpsIncGen`, and transform-dialect op documentation generation.

## Control Flow
CMake generates op declaration/definition fragments from `FuncTransformOps.td` and documentation under the Transform dialect.

## Dependencies
Depends on local `FuncTransformOps.td` and MLIR TableGen macros.

## Integration Points
Generated includes are consumed by `FuncTransformOps.h` and implementation files for transform extensions.

## Risks
These ops live in the Transform dialect while targeting Func IR, so documentation and dialect flags must stay clear.

## Test/Build Signals
Build signals are generated Func transform op includes and docs.
