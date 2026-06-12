# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/Transforms/Passes.h

## Purpose
`Passes.h` exposes generated Vector transform pass declarations and handwritten factory helpers.

## Important APIs/Data Structures
The header includes func ops, Vector transform options, and MLIR pass support. It includes generated declarations through `GEN_PASS_DECL` and generated registration through `GEN_PASS_REGISTRATION`. Handwritten factories are `createLowerVectorMaskPass()` and `createLowerVectorMultiReductionPass(VectorMultiReductionLowering option = InnerParallel)`.

## Control Flow
Clients include this header to construct Vector passes programmatically or register all generated Vector passes. The generated macros expand declarations and registration functions from `Passes.td`.

## Dependencies
The header depends on `mlir/Dialect/Func/IR/FuncOps.h`, `VectorTransforms.h`, and `mlir/Pass/Pass.h`, plus generated `Passes.h.inc`.

## Integration Points
Pass pipelines and tools use these factories and generated registration hooks. The passes operate on `func::FuncOp` according to `Passes.td`.

## Risks
The handwritten factory declarations must match implementations and generated pass definitions. Default lowering strategy should stay aligned with `Passes.td`.

## Test/Build Signals
Build signals include successful generation and inclusion of `Passes.h.inc`. Command-line pass registration tests and programmatic pass construction tests exercise the declarations.
