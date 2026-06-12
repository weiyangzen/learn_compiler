# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Utils/CMakeLists.txt

## Purpose
Defines the `MLIROpenACCUtils` library that packages shared OpenACC helper implementations for transforms and code generation.

## Important APIs/data structures
Uses `add_mlir_dialect_library` with `OpenACCUtils.cpp`, `OpenACCUtilsCG.cpp`, `OpenACCUtilsGPU.cpp`, `OpenACCUtilsLoop.cpp`, and `OpenACCUtilsTiling.cpp`.

## Control Flow
CMake creates one library target, declares OpenACC header roots, generated OpenACC dependencies, and public link dependencies. There is no runtime control flow.

## Dependencies
Depends on generated OpenACC pass/op/enum/attribute/interface/type headers and links Arith, ArithUtils, DataLayoutInterfaces, GPU, OpenACC dialect, IR, SCF, SCFUtils, Support, and TransformUtils.

## Integration Points
Transform passes link this library for compute-region construction, GPU module creation, value/symbol legality helpers, loop conversion, and tiling utilities.

## Risks
The target is shared by many passes, so missing link libraries can break unrelated transform builds. Generated dependency omissions can cause nondeterministic build failures.

## Test/build signals
Successful build of `MLIROpenACCUtils` and downstream `MLIROpenACCTransforms` is the main signal. Source-list changes should be validated by rebuilding OpenACC transform consumers.
