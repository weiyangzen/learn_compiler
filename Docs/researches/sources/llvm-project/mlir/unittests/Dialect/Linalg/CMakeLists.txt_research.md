# Research: sources/llvm-project/mlir/unittests/Dialect/Linalg/CMakeLists.txt

## Purpose
This file defines the Linalg dialect unittest target.

## Important APIs/Data Structures
It registers `InferConvolutionDimsTest.cpp` in `MLIRLinalgTests` and links `MLIRIR`, `MLIRArithDialect`, `MLIRFuncDialect`, `MLIRLinalgDialect`, and `MLIRTensorDialect`.

## Control Flow
CMake creates the target, then attaches all dialect libraries needed to construct and analyze convolution-like IR.

## Dependencies
The explicit dependencies reflect IR ownership, arithmetic body ops, function/module context, Linalg ops/interfaces, and tensor operands.

## Integration Points
This target hooks convolution dimension inference tests into MLIR's unittest build.

## Risks
The test constructs `linalg.generic` bodies, so missing Arith or Tensor libraries would break compilation/linking.

## Test/Build Signals
Successful build of `MLIRLinalgTests` confirms the required dialects are available for convolution inference tests.
