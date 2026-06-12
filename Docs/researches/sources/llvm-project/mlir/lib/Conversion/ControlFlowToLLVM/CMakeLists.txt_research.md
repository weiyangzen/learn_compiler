# Research: sources/llvm-project/mlir/lib/Conversion/ControlFlowToLLVM/CMakeLists.txt

## Purpose
Defines the `MLIRControlFlowToLLVM` conversion library for lowering ControlFlow dialect operations to the LLVM dialect.

## Important APIs/data structures
Uses `add_mlir_conversion_library` with `ControlFlowToLLVM.cpp`, generated pass dependency, and `intrinsics_gen`.

## Control Flow
CMake registers the source, exposes conversion headers, and links analysis, ControlFlow, LLVM common conversion, LLVMDialect, Pass, and TransformUtils libraries.

## Dependencies
Links `MLIRAnalysis`, `MLIRControlFlowDialect`, `MLIRLLVMCommonConversion`, `MLIRLLVMDialect`, `MLIRPass`, and `MLIRTransformUtils`; also depends on generated LLVM intrinsic metadata.

## Integration Points
Provides both direct CF-to-LLVM lowering and generic Convert-to-LLVM dialect interface support.

## Risks
The `intrinsics_gen` dependency is needed for LLVM dialect intrinsic-related support used by linked components. Missing LLVM common conversion breaks type conversion and one-to-N branch lowering.

## Test/build signals
Build success plus tests for `cf.br`, `cf.cond_br`, `cf.switch`, and `cf.assert` lowering to LLVM branch, switch, print/abort, and block signature conversion.
