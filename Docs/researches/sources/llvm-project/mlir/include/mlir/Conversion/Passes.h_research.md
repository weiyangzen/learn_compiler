# Research: sources/llvm-project/mlir/include/mlir/Conversion/Passes.h

## Purpose
Conversion Pass Construction and Registration. It declares public conversion pass, pattern population, type conversion, or helper APIs for the `Passes` conversion component.

## Important APIs/Data Structures
- Includes: `mlir/Conversion/AMDGPUToROCDL/AMDGPUToROCDL.h`, `mlir/Conversion/AffineToStandard/AffineToStandard.h`, `mlir/Conversion/ArithAndMathToAPFloat/ArithToAPFloat.h`, `mlir/Conversion/ArithAndMathToAPFloat/MathToAPFloat.h`, `mlir/Conversion/ArithToAMDGPU/ArithToAMDGPU.h`, `mlir/Conversion/ArithToArmSME/ArithToArmSME.h`, `mlir/Conversion/ArithToEmitC/ArithToEmitCPass.h`, `mlir/Conversion/ArithToLLVM/ArithToLLVM.h`, `mlir/Conversion/ArithToSPIRV/ArithToSPIRV.h`, `mlir/Conversion/ArmNeon2dToIntr/ArmNeon2dToIntr.h`, `mlir/Conversion/ArmSMEToLLVM/ArmSMEToLLVM.h`, `mlir/Conversion/ArmSMEToSCF/ArmSMEToSCF.h`, `mlir/Conversion/AsyncToLLVM/AsyncToLLVM.h`, `mlir/Conversion/BufferizationToMemRef/BufferizationToMemRef.h`, `mlir/Conversion/ComplexToLLVM/ComplexToLLVM.h`, `mlir/Conversion/ComplexToLibm/ComplexToLibm.h`, plus 65 more.
- Classes/structs: none declared directly.
- Enums and typedef-style aliases: none declared directly.
- Functions and generated declarations: `MLIR_CONVERSION_PASSES_H`, `GEN_PASS_REGISTRATION`.

## Control Flow
Conversion flow starts when a pass or driver constructs a conversion target/type converter, calls the declared population helpers, and lets dialect conversion apply the generated rewrite patterns. This header contributes declarations such as none declared directly to that pipeline.

## Dependencies
It depends on headers `mlir/Conversion/AMDGPUToROCDL/AMDGPUToROCDL.h`, `mlir/Conversion/AffineToStandard/AffineToStandard.h`, `mlir/Conversion/ArithAndMathToAPFloat/ArithToAPFloat.h`, `mlir/Conversion/ArithAndMathToAPFloat/MathToAPFloat.h`, `mlir/Conversion/ArithToAMDGPU/ArithToAMDGPU.h`, `mlir/Conversion/ArithToArmSME/ArithToArmSME.h`, `mlir/Conversion/ArithToEmitC/ArithToEmitCPass.h`, `mlir/Conversion/ArithToLLVM/ArithToLLVM.h`, `mlir/Conversion/ArithToSPIRV/ArithToSPIRV.h`, `mlir/Conversion/ArmNeon2dToIntr/ArmNeon2dToIntr.h`, `mlir/Conversion/ArmSMEToLLVM/ArmSMEToLLVM.h`, `mlir/Conversion/ArmSMEToSCF/ArmSMEToSCF.h`, `mlir/Conversion/AsyncToLLVM/AsyncToLLVM.h`, `mlir/Conversion/BufferizationToMemRef/BufferizationToMemRef.h`, `mlir/Conversion/ComplexToLLVM/ComplexToLLVM.h`, `mlir/Conversion/ComplexToLibm/ComplexToLibm.h`, `mlir/Conversion/ComplexToROCDLLibraryCalls/ComplexToROCDLLibraryCalls.h`, `mlir/Conversion/ComplexToSPIRV/ComplexToSPIRVPass.h`, plus 63 more; namespace use centers on `mlir`.

## Integration Points
Integrated by MLIR conversion pass registration, `Passes` library builds, and downstream tools that populate rewrite patterns or create conversion passes.

## Risks
- generated pass declarations must stay synchronized with TableGen pass records
- conversion helper signatures affect many rewrite patterns and legalization paths

## Test/Build Signals
- header guard `MLIR_CONVERSION_PASSES_H` protects repeated inclusion
- successful build requires generated `Passes.h.inc` declarations to exist
- dialect conversion tests should verify pass registration and pattern legality
