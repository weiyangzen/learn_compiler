# Research: sources/llvm-project/mlir/include/mlir/Conversion/Passes.td

## Purpose

`Passes.td` is the central TableGen registry for MLIR conversion passes. In this subset it provides the generated declarations consumed by the conversion headers, including SCF, SPIR-V, tensor, TOSA, UB, vector, XeGPU, XeVM, and related pass families.

## Important APIs and Data Structures

The file defines `Pass` and `InterfacePass` records such as `ReconcileUnrealizedCastsPass`, `SCFToControlFlowPass`, `ConvertSCFToOpenMPPass`, `SCFToSPIRV`, `ConvertAffineForToGPUPass`, `ConvertParallelLoopToGpuPass`, `SCFToEmitC`, `ConvertShapeToStandardPass`, `ConvertShapeConstraintsPass`, `ConvertSPIRVToLLVMPass`, `ConvertTensorToLinalgPass`, `ConvertTensorToSPIRVPass`, `TosaToArithPass`, `TosaToLinalg`, `TosaToLinalgNamed`, `TosaToMLProgram`, `TosaToSCFPass`, `TosaToSPIRVTosa`, `TosaToTensorPass`, `UBToLLVMConversionPass`, `UBToSPIRVConversionPass`, `ConvertVectorToGPU`, `ConvertVectorToSCF`, `ConvertVectorToArmSMEPass`, `ConvertVectorToLLVMPass`, `ConvertVectorToSPIRVPass`, `ConvertVectorToXeGPU`, `ConvertVectorToAMX`, `ConvertXeVMToLLVMPass`, and `ConvertXeGPUToXeVMPass`. Pass records carry command-line arguments, generated C++ declaration names, dependent dialects, constructors, summaries, descriptions, and options.

## Control Flow

TableGen consumes these records to emit pass declaration fragments in `mlir/Conversion/Passes.h.inc`. Client headers define `GEN_PASS_DECL_*` macros before including that generated file, selecting the declarations relevant to a conversion family. At runtime the generated pass classes and factories drive dialect conversion pipelines, while the descriptions and options define how users configure pass behavior.

## Dependencies

The file includes `mlir/Pass/PassBase.td` and `mlir/Dialect/Vector/Transforms/VectorTransformsBase.td`. Individual pass records reference many dialects through `dependentDialects`, including ControlFlow, OpenMP, LLVM, memref, SPIR-V, affine, gpu, EmitC, SCF, linalg, arith, tensor, MLProgram, UB, NVGPU, ArmSME, ArmSVE, XeGPU, XeVM, index, X86, and vector.

## Integration Points

This file is the contract between conversion headers and pass implementation files. Headers such as `SCFToControlFlow.h`, `TensorToSPIRVPass.h`, `TosaToLinalg.h`, and `ConvertVectorToLLVMPass.h` include the generated declarations derived from this file. Command-line tools and pass pipelines use the pass arguments and option names declared here.

## Risks

Changing pass names, generated declaration identifiers, constructors, or option defaults can break public headers, command-line compatibility, pipeline serialization, and downstream users. Dependent dialect omissions can cause passes to fail when loading or materializing converted operations. Some options encode ABI-sensitive behavior, such as index bit width, SPIR-V client API address-space mapping, vector lowering strategy, and XeGPU index width.

## Test and Build Signals

Build signals include successful TableGen generation of `Passes.h.inc` and compilation of all headers that select `GEN_PASS_DECL_*` fragments. Runtime signals include pass registration, command-line option parsing, and conversion tests that exercise SCF, SPIR-V, tensor, TOSA, UB, vector, and XeGPU/XeVM pipelines with the declared dependent dialects loaded.
