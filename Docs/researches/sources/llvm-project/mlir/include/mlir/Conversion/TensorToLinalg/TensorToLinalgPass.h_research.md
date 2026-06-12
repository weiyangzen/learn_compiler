# Research: sources/llvm-project/mlir/include/mlir/Conversion/TensorToLinalg/TensorToLinalgPass.h

## Purpose

This header exposes the generated pass declaration for Tensor-to-Linalg conversion.

## Important APIs and Data Structures

The file selects `GEN_PASS_DECL_CONVERTTENSORTOLINALGPASS` from `Passes.h.inc` and references `ModuleOp` through a forward declaration.

## Control Flow

Clients include this header to access the generated `convert-tensor-to-linalg` pass declaration. The pass invokes Tensor-to-Linalg rewrite patterns to convert supported Tensor dialect operations at module scope.

## Dependencies

Direct dependencies are `mlir/Pass/Pass.h` and generated declarations. Semantic dependencies include Tensor, Linalg, arith, module pass infrastructure, and pattern population from `TensorToLinalg.h`.

## Integration Points

The pass wraps the pattern-level API for pass pipelines and command-line use. It can precede bufferization or further Linalg lowering.

## Risks

The generated declaration must match `Passes.td`. Partial conversion behavior must be clear because not every Tensor operation necessarily maps to Linalg.

## Test and Build Signals

Build signals include generated pass declaration compilation. Test signals include command-line pass registration and Tensor dialect tests that produce expected Linalg operations.
