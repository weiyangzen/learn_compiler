# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/Transforms/CMakeLists.txt

## Purpose
This CMake file generates Vector transform option enums and pass declarations/C API bindings.

## Important APIs/Data Structures
With `VectorTransformsBase.td`, it generates `VectorTransformsEnums.h.inc` and `VectorTransformsEnums.cpp.inc`. With `Passes.td`, it generates `Passes.h.inc`, `Passes.capi.h.inc`, and `Passes.capi.cpp.inc` using the `Vector` pass name prefix. It registers `MLIRVectorTransformsIncGen` and generates pass docs with `add_mlir_doc(Passes VectorPasses ./ -gen-pass-doc)`.

## Control Flow
CMake first emits transform enum includes, then switches to pass definitions and emits C++ declarations plus C API files. The generated target groups these outputs for downstream dependencies.

## Dependencies
The file depends on MLIR TableGen CMake macros and the adjacent TableGen files. It assumes `VectorTransformsBase.td` exists in the same transform include area even though it is not part of this work item.

## Integration Points
Generated pass declarations are included by `Passes.h`. Generated enums are consumed by Vector transform options and transform ops. C API outputs expose Vector passes to MLIR's C API.

## Risks
Generated pass names and prefixes must stay stable for command-line and C API users. Missing enum generation would break transform option types used by headers such as `LoweringPatterns.h` and `VectorTransformOps.h`.

## Test/Build Signals
Build signals include successful generation of enum/pass/C API include files and pass docs. Pass registration tests and command-line `mlir-opt` pass availability exercise the generated artifacts.
