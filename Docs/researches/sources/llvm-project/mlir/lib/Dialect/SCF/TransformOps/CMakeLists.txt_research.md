# Research: sources/llvm-project/mlir/lib/Dialect/SCF/TransformOps/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRSCFTransformOps` dialect library. The target builds SCF-specific transform dialect operations from `SCFTransformOps.cpp`, declares its generated TableGen dependency, and links the dialects and transform utilities needed by those transform ops.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRSCFTransformOps ...)` creates the library target.
- Source file: `SCFTransformOps.cpp`.
- `ADDITIONAL_HEADER_DIRS` points at `${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/SCF/TransformOps`.
- `DEPENDS MLIRSCFTransformOpsIncGen` ensures generated transform op declarations/definitions are available before compilation.
- Public link dependencies include Affine, Func, IR, LoopLikeInterface, SCF dialect, SCF-to-ControlFlow conversion, SCF transforms, SCF utilities, Transform dialect, and Vector dialect.

## Control Flow

CMake evaluates this target as part of the MLIR SCF dialect build. It first records the source and public header directory, then orders compilation after `MLIRSCFTransformOpsIncGen`. The target is linked with the libraries that provide payload operations, transform dialect interfaces, loop utilities, and conversion/transformation helpers used by `SCFTransformOps.cpp`.

## Dependencies

- Generated TableGen target: `MLIRSCFTransformOpsIncGen`.
- Runtime/compile dependencies: `MLIRAffineDialect`, `MLIRFuncDialect`, `MLIRIR`, `MLIRLoopLikeInterface`, `MLIRSCFDialect`, `MLIRSCFToControlFlow`, `MLIRSCFTransforms`, `MLIRSCFUtils`, `MLIRTransformDialect`, and `MLIRVectorDialect`.
- The single implementation file includes SCF transform op definitions generated from the transform ops TableGen source.

## Integration Points

- Downstream MLIR tools that register the SCF transform dialect extension need this library linked.
- `MLIRSCFTransforms` and `MLIRSCFUtils` provide the imperative helpers invoked by the transform ops, such as loop conversion, peeling, pipelining, coalescing, and fusion.
- The public link setting makes these dependencies visible to targets that consume SCF transform ops.

## Risks

- Missing `MLIRSCFTransformOpsIncGen` causes include-time failures for generated `.inc` files.
- Dropping transform, SCF utility, or affine/vector dependencies can lead to unresolved symbols because `SCFTransformOps.cpp` delegates to helpers from all of those libraries.
- Adding new transform ops in `SCFTransformOps.cpp` may require expanding this link list to include new dialect or utility libraries.

## Test/build signals

- A clean build of `MLIRSCFTransformOps` validates generated include ordering and link closure.
- Transform dialect tests that use SCF transform ops indirectly validate this target.
- Linker errors mentioning loop unroll, pipelining, SCF-to-CF, or transform interfaces usually indicate this CMake dependency list is incomplete.
