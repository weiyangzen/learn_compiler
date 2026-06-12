# Research: sources/llvm-project/mlir/unittests/Target/LLVM/CMakeLists.txt

## Purpose
This CMake file defines `MLIRTargetLLVMTests`, the unit-test target for MLIR-to-LLVM bitcode, NVVM, and ROCDL serialization.

## Important APIs and Data Structures
`add_mlir_unittest`, `target_link_libraries`, `LLVM_LINK_COMPONENTS`, optional `MLIR_RUN_XFAIL_TESTS`, and conditional native-target linking.

## Control Flow
CMake builds three serialization test sources, links MLIR LLVM/NVVM/ROCDL/GPU dialect and translation libraries plus LLVM target components, and conditionally links the native target when native target tests are enabled.

## Dependencies
Depends on MLIR target LLVM libraries, GPU/NVVM/ROCDL/LLVM dialects and translations, all-dialects registration, and LLVM target support such as `TargetParser` and `MC`.

## Integration Points
This is the build integration point for target serialization tests that exercise lowering MLIR GPU/LLVM dialect modules into LLVM IR, ISA, or binary objects.

## Risks
Target availability is configuration-dependent. Missing optional target components can compile tests but disable or skip cases through preprocessor guards.

## Test and Build Signals
Successful `MLIRTargetLLVMTests` build and target-specific tests passing or being explicitly skipped/disabled are the expected signals.
