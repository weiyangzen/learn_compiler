# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/Dialect/ArmNeon/CMakeLists.txt

## Purpose
Builds the ArmNeon-to-LLVMIR translation library.

## Important APIs/data structures
Defines `MLIRArmNeonToLLVMIRTranslation` from `ArmNeonToLLVMIRTranslation.cpp`.

## Control Flow
The target depends on generated ArmNeon conversion includes, links LLVM Core, and links the ArmNeon dialect plus core MLIR LLVMIR export support.

## Dependencies
`MLIRArmNeonConversionsIncGen`, `MLIRArmNeonDialect`, `MLIRIR`, `MLIRLLVMDialect`, `MLIRSupport`, and `MLIRTargetLLVMIRExport`.

## Integration Points
Linked into `MLIRToLLVMIRTranslationRegistration` by the parent LLVMIR CMake file.

## Risks
If the generated conversion dependency is missing or stale, the C++ translation unit will not compile. Link omissions can make the dialect translation unavailable at runtime.

## Test/build signals
Primary signal is successful build of the library and command-line translation tests that require ArmNeon registration.
