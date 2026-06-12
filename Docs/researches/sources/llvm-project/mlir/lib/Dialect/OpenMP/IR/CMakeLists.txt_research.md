# Research: sources/llvm-project/mlir/lib/Dialect/OpenMP/IR/CMakeLists.txt

## Purpose
Defines the `MLIROpenMPDialect` library for OpenMP IR operation and dialect support.

## Important APIs/data structures
Uses `add_mlir_dialect_library` with `OpenMPDialect.cpp`, generated OpenMP dependencies, LLVM `TargetParser` link component, and public MLIR/OpenACCMPCommon link libraries.

## Control Flow
CMake configures the OpenMP dialect library, generated header dependencies, include root, link components, and public link dependencies.

## Dependencies
Depends on `omp_gen`, OpenMP op/interface/type generated headers, `MLIRIR`, `MLIRLLVMDialect`, `MLIRFuncDialect`, and `MLIROpenACCMPCommon`.

## Integration Points
Links the OpenMP dialect against common OpenACC/OpenMP atomic interfaces. Downstream OpenMP transforms and tools consume this target for dialect registration and op definitions.

## Risks
Generated dependency omissions can cause build races. The common-interface link is required for atomic interface availability; removing it can create unresolved symbols or missing interface registrations.

## Test/build signals
Successful build of `MLIROpenMPDialect`, OpenMP parser/verification tests, and consumers linking OpenMP IR are the relevant signals.
