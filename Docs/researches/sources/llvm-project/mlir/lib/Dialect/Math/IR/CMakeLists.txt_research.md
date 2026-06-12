# Research: sources/llvm-project/mlir/lib/Dialect/Math/IR/CMakeLists.txt

## Purpose
This file defines the `MLIRMathDialect` library containing Math dialect registration and operation implementations.

## Important APIs/data structures
It uses `add_mlir_dialect_library` with `MathOps.cpp` and `MathDialect.cpp`. It declares `MLIRMathOpsIncGen` as the generated TableGen dependency and exports `${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/Math` as an additional header directory.

## Control Flow
CMake configures the dialect target, ensures generated op include files are built, and compiles the dialect and op implementation sources.

## Dependencies
The target links publicly against `MLIRArithDialect`, `MLIRDialect`, `MLIRIR`, and `MLIRUBDialect`. These are needed for constant materialization, folding, generated dialect support, and poison constant materialization.

## Integration Points
Math transforms and downstream dialect users link this library to access Math ops, folding hooks, materialization, and dialect registration.

## Risks
If `MLIRMathOpsIncGen` is missing or stale, generated include use in `MathOps.cpp` and `MathDialect.cpp` fails. Link dependencies must include dialects referenced by op folding/materialization logic, especially Arith and UB.

## Test/build signals
Successful build of `MLIRMathDialect` is the main signal. Folding tests, parser/printer tests, and constant materialization tests validate the linked implementation.
