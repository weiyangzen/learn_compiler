# Research: sources/llvm-project/mlir/lib/CMakeLists.txt

## Purpose
This top-level MLIR library CMake file wires the major MLIR library subdirectories and defines aggregate registration libraries for all dialects, all passes, and all extensions.

## Important APIs/data structures
It uses `add_flag_if_supported`, many `add_subdirectory` calls, `get_property` for `MLIR_DIALECT_LIBS`, `MLIR_CONVERSION_LIBS`, and `MLIR_EXTENSION_LIBS`, and `add_mlir_library` for `MLIRRegisterAllDialects`, `MLIRRegisterAllPasses`, and `MLIRRegisterAllExtensions`.

## Control Flow
CMake first enables `-Werror=global-constructors` when supported, then descends into MLIR component directories such as IR, Parser, Pass, Target, Transforms, CAPI-related dependencies, and tools. After component libraries have registered themselves in global properties, it gathers dialect, conversion, and extension library lists and builds aggregate registration libraries from `RegisterAllDialects.cpp`, `RegisterAllPasses.cpp`, and `RegisterAllExtensions.cpp`.

## Dependencies
The file depends on the presence of all listed subdirectories and global CMake properties populated by those subdirectories. `MLIRRegisterAllPasses` explicitly depends on `mlir-headers` because dialect pass registration headers may depend on TableGen outputs.

## Integration Points
The registration libraries produced here are consumed by `sources/llvm-project/mlir/lib/CAPI/RegisterEverything/CMakeLists.txt`. They provide the C API convenience layer with one-shot registration for dialects, passes, and extensions.

## Risks
Subdirectory ordering matters because global library properties must be populated before aggregate registration libraries are declared. Adding new top-level components may require new `add_subdirectory` calls or registration property handling. The global-constructor warning policy can break builds if new code introduces global constructors.

## Test/build signals
Successful full MLIR library configuration/build is the main signal. Specific signals include generated `mlir-headers` availability before `MLIRRegisterAllPasses`, populated dialect/conversion/extension properties, and successful linking of aggregate registration libraries and C API register-everything wrappers.
