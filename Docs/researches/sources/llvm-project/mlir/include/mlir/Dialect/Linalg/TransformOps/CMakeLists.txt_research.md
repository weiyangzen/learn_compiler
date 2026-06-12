# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/TransformOps/CMakeLists.txt

## Purpose
This CMake file wires the Linalg transform and match TableGen files into generated headers, generated C++ definitions, TableGen targets, and generated documentation.

## Important APIs/Data Structures
It sets `LLVM_TARGET_DEFINITIONS` to `LinalgMatchOps.td`, `LinalgTransformOps.td`, and `LinalgTransformEnums.td`. It emits `LinalgMatchOps.h.inc/.cpp.inc`, `LinalgTransformOps.h.inc/.cpp.inc`, and `LinalgTransformOpsEnums.h.inc/.cpp.inc`. It defines TableGen targets `MLIRLinalgMatchOpsIncGen`, `MLIRLinalgTransformOpsIncGen`, and `MLIRLinalgTransformEnumsIncGen`.

## Control Flow
CMake configures TableGen invocations in sequence: match ops, transform ops, then enums. It also registers documentation generation for `LinalgStructuredMatchOps` and `LinalgStructuredTransformOps` under the Transform dialect documentation.

## Dependencies
The file depends on MLIR CMake macros such as `mlir_tablegen`, `add_mlir_dialect_tablegen_target`, and `add_mlir_doc`. It depends directly on the three TableGen source files in the same directory.

## Integration Points
The generated `.inc` files are included by `LinalgMatchOps.h`, `LinalgTransformOps.h`, and corresponding implementation files. Documentation output integrates these ops into the dialect docs generated for MLIR.

## Risks
Target or output-name drift breaks include paths used by headers and source files. Forgetting to add a new TableGen file here would leave generated declarations missing. Documentation generation must stay aligned with dialect names or user-facing op docs can disappear.

## Test/Build Signals
The build should produce all six generated `.inc` outputs and three TableGen targets. A docs build should produce the structured match and transform op documentation. Compile failures in headers that include these generated files are the fastest signal of a CMake/TableGen mismatch.
