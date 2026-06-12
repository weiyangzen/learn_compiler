# Research: sources/llvm-project/mlir/lib/Conversion/TensorToLinalg/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRTensorToLinalg` conversion library.

## Important APIs/data structures
The target contains `TensorToLinalg.cpp` and `TensorToLinalgPass.cpp`, adds Linalg and IR header directories, and depends on generated conversion pass declarations.

## Control Flow
CMake registers the library and links the IR, Pass, Linalg dialect/transforms, Support, TransformUtils, and Tensor dialect libraries needed by pattern population and the pass.

## Dependencies
Explicit linked dependencies are MLIRIR, MLIRPass, MLIRLinalgDialect, MLIRLinalgTransforms, MLIRSupport, MLIRTransformUtils, and MLIRTensorDialect.

## Integration Points
The library exposes tensor-to-linalg pattern population and a pass that currently targets tensor pad decomposition.

## Risks
The conversion surface is intentionally small; consumers expecting broad Tensor dialect lowering may be surprised. Build dependencies must include Linalg transforms because the only current pattern is a Linalg transform pattern.

## Test/build signals
Build validates both source files and generated pass declarations. Tests should verify `tensor.pad` becomes legal Linalg/Tensor/Arith IR after partial conversion.
