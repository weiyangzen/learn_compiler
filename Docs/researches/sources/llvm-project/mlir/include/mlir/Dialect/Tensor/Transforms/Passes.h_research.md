# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tensor/Transforms/Passes.h

## Purpose
This header exposes Tensor transform pass declarations and registration helpers generated from `Passes.td`.

## Important APIs and Data Structures
The header includes `mlir/Pass/Pass.h`, opens `mlir::tensor`, defines `GEN_PASS_DECL_FOLDTENSORSUBSETOPSPASS`, includes `Passes.h.inc`, then defines `GEN_PASS_REGISTRATION` and includes the same generated file again. The generated content supplies the pass creation declaration and registration functions.

## Control Flow
C++ users include this header to create or register Tensor passes. The macro-controlled generated include expands different sections depending on which `GEN_PASS_*` macro is defined.

## Dependencies
The header depends on MLIR pass infrastructure and generated `mlir/Dialect/Tensor/Transforms/Passes.h.inc`. The generated file depends on `Passes.td` and the Tensor transform incgen target.

## Integration Points
This is the public C++ entry point for Tensor transform passes, especially the subset folding pass declared in `Passes.td`. Pass pipelines and tools include it to register Tensor passes with MLIR's pass manager.

## Risks
The double include pattern is macro-sensitive; incorrect macro names or stale generated files can remove declarations or registration code. Adding a pass in TableGen without rebuilding generated includes leaves the public header out of sync.

## Test and Build Signals
Build signals include successful compilation of users that call Tensor pass registration. Test signals include command-line pass registration and execution of `fold-tensor-subset-ops`.
