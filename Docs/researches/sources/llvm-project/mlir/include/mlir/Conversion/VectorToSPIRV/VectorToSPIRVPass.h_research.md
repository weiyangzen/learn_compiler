# Research: sources/llvm-project/mlir/include/mlir/Conversion/VectorToSPIRV/VectorToSPIRVPass.h

## Purpose

`VectorToSPIRVPass.h` exposes the generated pass declaration for Vector-to-SPIR-V lowering.

## Important APIs and Data Structures

The file selects `GEN_PASS_DECL_CONVERTVECTORTOSPIRVPASS` from `Passes.h.inc` and forward-declares `ModuleOp`.

## Control Flow

Clients include this header to construct or register the generated `convert-vector-to-spirv` pass. The pass applies patterns declared in `VectorToSPIRV.h`.

## Dependencies

Direct dependencies are `mlir/Pass/Pass.h` and generated declarations. Semantic dependencies include Vector, SPIR-V, UB dialect, SPIR-V type conversion, and module/pass infrastructure.

## Integration Points

The pass is part of SPIR-V lowering pipelines and can run with SCF, Tensor, Func, and GPU-to-SPIR-V conversions.

## Risks

The pass depends on target SPIR-V capabilities for vector operations and dot products. Generated declaration names must remain synchronized with `Passes.td`.

## Test and Build Signals

Build signals include pass declaration generation and compilation. Test signals include command-line pass registration and legal SPIR-V output from vector operations under target constraints.
