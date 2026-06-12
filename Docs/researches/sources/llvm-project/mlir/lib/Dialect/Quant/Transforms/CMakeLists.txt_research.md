# Research: sources/llvm-project/mlir/lib/Dialect/Quant/Transforms/CMakeLists.txt

## Purpose
This file defines the `MLIRQuantTransforms` library containing Quant dialect transformation passes.

## Important APIs/data structures
It uses `add_mlir_dialect_library` with sources `LowerQuantOps.cpp`, `NormalizeQuantTypes.cpp`, and `StripFuncQuantTypes.cpp`. It declares generated pass dependencies and public link libraries.

## Control Flow
CMake creates the transform target, ensures generated pass declarations are available, and links all dialects and transform utilities needed by the pass implementations.

## Dependencies
The target depends on `MLIRQuantTransformsIncGen`. Link dependencies include Arith, Func, FuncTransforms, Index, IR, Linalg, LinalgUtils, Pass, QuantDialect, Shape, Tensor, Transforms, and TransformUtils libraries.

## Integration Points
This target packages pass implementations that lower Quant casts, normalize sub-channel types, and strip quantized function signatures. It is consumed by pass registration and downstream tools that need Quant transformations.

## Risks
The link list is broad because lowering emits arith, linalg, shape, and tensor ops, while type conversions use func transform utilities. Missing a dependency may appear only as link failures in shared-library builds. Generated pass declarations must stay synchronized with `Passes.td`.

## Test/build signals
Successful build compiles all Quant transform sources after `Passes.h.inc` generation. Transform tests should be able to load and run lower, normalize, and strip passes without unresolved dialect or pass symbols.
