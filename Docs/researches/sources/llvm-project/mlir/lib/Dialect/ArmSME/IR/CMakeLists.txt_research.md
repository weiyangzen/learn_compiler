# Research: sources/llvm-project/mlir/lib/Dialect/ArmSME/IR/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRArmSMEDialect` library.

## Important APIs/data structures
It builds `ArmSME.cpp` and `Utils.cpp`, exposes the ArmSME include directory, depends on `MLIRArmSMEOpsIncGen` and `MLIRArmSMEIntrinsicOpsIncGen`, and links core IR, LLVM dialect, MemRef, SCF, side-effect interfaces, and Vector.

## Control Flow
CMake ensures generated ArmSME operation and intrinsic operation code is available before compiling the dialect and utility implementations.

## Dependencies
The link dependencies cover dialect operation definitions and utility code that references MemRef, SCF, Vector, LLVM dialect, and side-effect interfaces.

## Integration Points
ArmSME transform targets and downstream conversion pipelines link this dialect library to construct and verify ArmSME IR.

## Risks
Generated dependency omissions can cause parallel-build races. Adding utilities that reference new dialects requires extending the link list.

## Test/build signals
Successful build of `MLIRArmSMEDialect` plus tests that load and verify ArmSME IR are the main signals.
