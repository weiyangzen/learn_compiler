# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/Transforms/Passes.td

## Purpose
`Passes.td` defines MLIR pass metadata for Vector dialect lowering passes.

## Important APIs/Data Structures
The file defines `LowerVectorMaskPass` with command name `lower-vector-mask`, `LowerVectorMultiReduction` with command name `lower-vector-multi-reduction`, and `LowerVectorToFromElementsToShuffleTree` with command name `lower-vector-to-from-elements-to-shuffle-tree`. The multi-reduction pass has option `loweringStrategy` exposed as `lowering-strategy` with enum values `inner-parallel` and `inner-reduction`.

## Control Flow
TableGen reads the pass definitions and emits C++ declarations, registration code, C API bindings, command-line option definitions, and documentation. At runtime, registered passes run on `func::FuncOp`.

## Dependencies
The file includes `mlir/Pass/PassBase.td`. It references `mlir::vector::VectorMultiReductionLowering`, whose generated enum declarations come from Vector transform base TableGen.

## Integration Points
Generated output is included by `Passes.h` and generated C API files. The pass constructors connect to handwritten C++ factories for mask and multi-reduction lowering.

## Risks
Pass command names and option names are user-facing and should remain stable. The multi-reduction option values must remain aligned with the enum and implementation behavior.

## Test/Build Signals
Build signals include successful pass TableGen generation. `mlir-opt --help`, pass registration tests, and FileCheck-based lowering tests provide behavioral coverage.
