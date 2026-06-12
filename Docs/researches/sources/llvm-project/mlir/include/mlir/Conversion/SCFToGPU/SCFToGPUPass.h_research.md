# Research: sources/llvm-project/mlir/include/mlir/Conversion/SCFToGPU/SCFToGPUPass.h

## Purpose

This header exposes generated pass declarations for converting affine and SCF parallel loops to GPU launches.

## Important APIs and Data Structures

The file selects `GEN_PASS_DECL_CONVERTAFFINEFORTOGPUPASS` and `GEN_PASS_DECL_CONVERTPARALLELLOOPTOGPUPASS` from `Passes.h.inc`. It references `InterfacePass`, `Pass`, and function interfaces through included MLIR pass and function-interface headers.

## Control Flow

Pass users include this header to construct or register the generated passes. `Passes.td` defines `convert-affine-for-to-gpu` as a `FunctionOpInterface` pass with block/thread dimension options and `convert-parallel-loops-to-gpu` as a pass that maps `scf.parallel` operations to `gpu.launch`.

## Dependencies

The header includes `mlir/Interfaces/FunctionInterfaces.h`, `mlir/Pass/Pass.h`, `mlir/Support/LLVM.h`, `<memory>`, and generated pass declarations. It semantically depends on affine, SCF, and GPU dialect lowering.

## Integration Points

The pass declarations wrap the utility APIs from `SCFToGPU.h` for pipeline registration and command-line execution.

## Risks

The generated macro names must match `Passes.td`. Pass options for GPU block and thread dimensions control mapping shape and can produce invalid launch assumptions if callers skip dependence analysis.

## Test and Build Signals

Build signals include generated declaration availability and pass registration. Test signals include command-line pipelines accepting `convert-affine-for-to-gpu` and `convert-parallel-loops-to-gpu` and producing GPU launch IR.
