# Research: sources/llvm-project/mlir/include/mlir/Conversion/VectorToLLVM/ConvertVectorToLLVMPass.h

## Purpose

This header exposes the generated pass declaration for Vector-to-LLVM lowering.

## Important APIs and Data Structures

The file includes `ConvertVectorToLLVM.h` and vector transform option definitions, then selects `GEN_PASS_DECL_CONVERTVECTORTOLLVMPASS`. It references `Pass`.

## Control Flow

Clients include this header to use the `convert-vector-to-llvm` pass. `Passes.td` defines options for FP reassociation, 32-bit vector indices, vector alignment, ArmNeon, ArmSVE, Arm I8MM, Arm BF16, X86, vector contract lowering, and vector transpose lowering.

## Dependencies

Direct dependencies include the Vector-to-LLVM pattern API, `mlir/Dialect/Vector/Transforms/VectorTransforms.h`, and generated pass declarations. Semantic dependencies include Vector, LLVM, optional architecture-specific dialects, and vector transform lowering enums.

## Integration Points

The pass wraps `populateVectorToLLVMConversionPatterns` and related vector transform lowering controls for command-line and pipeline use.

## Risks

Option combinations can change generated IR substantially and may require conditional dialect dependencies in C++. Architecture-specific toggles must be aligned with target features. Numeric and alignment options can affect correctness, not just performance.

## Test and Build Signals

Build signals include generated pass declaration and enum option compilation. Test signals include pass option parsing and representative vector contractions, transposes, reductions, transfers, and architecture-specific paths lowering to LLVM-compatible IR.
