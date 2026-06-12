# Research: sources/llvm-project/mlir/examples/toy/Ch3/CMakeLists.txt

## Purpose
Defines the build for the Ch3 Toy compiler target, adding canonicalization support and generated rewrite patterns on top of the Ch2 MLIR front end.

## Important APIs/Data Structures
- Adds `include_directories(include)` and descends into `include` for ODS generation.
- Sets `LLVM_TARGET_DEFINITIONS mlir/ToyCombine.td` and generates `ToyCombine.inc` with `-gen-rewriters`.
- Declares `ToyCh3CombineIncGen` and includes it in `toyc-ch3` dependencies along with `ToyCh3OpsIncGen`.
- Adds `mlir/ToyCombine.cpp` to the chapter target.
- Links `MLIRPass` in addition to the Ch2 MLIR libraries.

## Control Flow
CMake generates operation declarations/definitions through the include subdirectory, generates rewrite-pattern includes from `ToyCombine.td`, then compiles the executable with dialect, codegen, driver, AST, and canonicalization sources.

## Dependencies
Depends on TableGen, DRR pattern generation, MLIR pass infrastructure, and the Toy operation definitions exposing canonicalizer hooks.

## Integration Points
This build file enables `toyc-ch3 -opt` by compiling `ToyCombine.cpp` and linking pass infrastructure used by the driver. `ToyCombine.inc` is included by the optimizer implementation.

## Risks
The generated `ToyCombine.inc` must be available before compiling `ToyCombine.cpp`. If an op loses `hasCanonicalizer` in ODS while C++ still defines `getCanonicalizationPatterns`, builds can fail. Missing `MLIRPass` prevents the driver from linking optimization support.

## Test/Build Signals
Primary signal is building `toyc-ch3`. Runtime signals include `toyc-ch3 -emit=mlir -opt input.toy` simplifying redundant reshape/transpose patterns and accepting pass-manager command-line options.
