# Research: sources/llvm-project/mlir/lib/Dialect/Affine/TransformOps/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRAffineTransformOps` dialect library. The library contains the C++ implementation of affine transform dialect operations and wires the generated transform op definitions into the MLIR build.

## Important APIs/data structures
The central build API is `add_mlir_dialect_library(MLIRAffineTransformOps ...)`. It compiles `AffineTransformOps.cpp`, declares `${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/Affine/TransformOps` as an additional header directory, and depends on `MLIRAffineTransformOpsIncGen`.

## Control Flow
At configure time, CMake creates a dialect library target from the single implementation file. Generated include dependencies are listed before linking so tablegen output is available when the source includes `AffineTransformOps.cpp.inc`. Link libraries are public, making them available to targets that consume `MLIRAffineTransformOps`.

## Dependencies
The library links `MLIRAffineAnalysis`, `MLIRAffineDialect`, `MLIRAffineTransforms`, `MLIRAffineUtils`, `MLIRFuncDialect`, `MLIRIR`, `MLIRTransformDialect`, and `MLIRVectorDialect`. `MLIRAffineDialect` is listed twice, which is redundant but harmless in normal CMake target-link processing.

## Integration Points
This target is the build-level integration point for `registerTransformDialectExtension` in `AffineTransformOps.cpp`. Downstream tools or libraries that need affine transform dialect ops should link this target so the generated op classes, affine utilities, transform dialect interfaces, and vector dialect references are available.

## Risks
Missing `MLIRAffineTransformOpsIncGen` would break generated include availability. Missing public link dependencies would surface as unresolved symbols or incomplete dialect registration in downstream tools. The duplicate affine dialect entry is not behaviorally risky but can obscure dependency review.

## Test/build signals
A successful build of `MLIRAffineTransformOps` verifies that generated transform op declarations are produced and that all linked affine, transform, and vector symbols resolve. Transform dialect tests that instantiate affine transform ops indirectly validate this CMake target.
