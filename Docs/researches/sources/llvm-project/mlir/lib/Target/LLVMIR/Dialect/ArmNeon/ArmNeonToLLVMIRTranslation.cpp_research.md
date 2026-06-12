# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/Dialect/ArmNeon/ArmNeonToLLVMIRTranslation.cpp

## Purpose
Registers and implements the ArmNeon dialect's LLVM IR translation interface.

## Important APIs/data structures
`ArmNeonDialectLLVMIRTranslationInterface`, `convertOperation`, `registerArmNeonDialectTranslation(DialectRegistry &)`, and `registerArmNeonDialectTranslation(MLIRContext &)`.

## Control Flow
The conversion interface receives an operation and includes generated `ArmNeonConversions.inc` code that matches supported operations and emits LLVM AArch64 intrinsics. If no generated case matches, it returns failure.

## Dependencies
Depends on the ArmNeon dialect, MLIR module translation interface, LLVM IRBuilder, and AArch64 intrinsic declarations.

## Integration Points
Installed into the dialect registry so `mlir-to-llvmir` and target compilation can lower ArmNeon operations when the translation registration library is linked.

## Risks
Coverage is entirely controlled by the generated conversions include. Unsupported ArmNeon ops fail translation rather than falling back.

## Test/build signals
Build depends on `MLIRArmNeonConversionsIncGen`. Tests should translate each generated ArmNeon op to the expected LLVM intrinsic calls.
