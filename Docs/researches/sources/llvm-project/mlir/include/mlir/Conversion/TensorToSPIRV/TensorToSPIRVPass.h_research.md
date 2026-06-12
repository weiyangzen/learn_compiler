# Research: sources/llvm-project/mlir/include/mlir/Conversion/TensorToSPIRV/TensorToSPIRVPass.h

## Purpose

This header exposes the generated pass declaration for Tensor-to-SPIR-V conversion.

## Important APIs and Data Structures

The file selects `GEN_PASS_DECL_CONVERTTENSORTOSPIRVPASS` from `Passes.h.inc` and forward-declares `ModuleOp`.

## Control Flow

Pass clients include the header to use `convert-tensor-to-spirv`. `Passes.td` gives the pass options for emulating sub-32-bit scalar types and unsupported float types.

## Dependencies

Direct dependencies are `mlir/Pass/Pass.h` and generated declarations. Semantic dependencies include Tensor, SPIR-V, SPIR-V type conversion, and target-environment type support.

## Integration Points

The pass wraps `populateTensorToSPIRVPatterns` for pipeline use and typically runs with other SPIR-V lowerings for functions, SCF, vectors, and memory.

## Risks

Type emulation options affect ABI and arithmetic representation. Direct tensor lowering may be inappropriate for large tensors or targets with limited local storage/registers.

## Test and Build Signals

Build signals include generated pass declaration compilation. Test signals include conversion with emulation options enabled/disabled and verification against SPIR-V target type capabilities.
