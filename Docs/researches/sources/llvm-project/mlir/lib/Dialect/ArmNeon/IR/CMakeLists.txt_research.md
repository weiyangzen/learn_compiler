# Research: sources/llvm-project/mlir/lib/Dialect/ArmNeon/IR/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRArmNeonDialect` library.

## Important APIs/data structures
It uses `add_mlir_dialect_library` to compile `ArmNeonDialect.cpp`, records the ArmNeon include directory, depends on `MLIRArmNeonIncGen`, and links `MLIRIR` and `MLIRSideEffectInterfaces`.

## Control Flow
CMake arranges generated ArmNeon operation headers/classes to be available before compiling the dialect implementation.

## Dependencies
The explicit generated dependency is `MLIRArmNeonIncGen`; link dependencies are core IR and side-effect interfaces.

## Integration Points
Other targets link this library to parse, verify, print, and construct ArmNeon operations. The transform and lowering libraries also depend on it.

## Risks
A missing TableGen dependency would cause generated include build races. New op interfaces may require additional link libraries here.

## Test/build signals
Successful build of `MLIRArmNeonDialect` and tests that load the ArmNeon dialect are the main signals.
