# Research: sources/llvm-project/mlir/lib/Tools/Plugins/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRPluginsLib` library that contains common runtime plugin-loading support for MLIR tools.

## Important APIs/data structures
The build target is declared with `add_mlir_library(MLIRPluginsLib ...)`. Its sources are `DialectPlugin.cpp` and `PassPlugin.cpp`. It exposes headers from `${MLIR_MAIN_INCLUDE_DIR}/mlir/Tools/Plugins`.

## Control Flow
CMake collects the two plugin loader implementations into one library target and declares public link dependencies. Consumers can link against `MLIRPluginsLib` to get both dialect-plugin and pass-plugin loading APIs.

## Dependencies
The target links publicly against `MLIRIR`, `MLIRPass`, and `MLIRSupport`. These provide dialect registry support, pass registry support, plugin ABI definitions, diagnostics/errors, and dynamic-library utilities used by the implementation files.

## Integration Points
`MLIROptLib` links this target to support `--load-pass-plugin` and `--load-dialect-plugin`. Other MLIR command-line tools can reuse the same library when they need the standard plugin entry-point checks.

## Risks
Because the library is public and shared by tools, dependency changes can propagate widely. Removing either implementation source or changing public link dependencies can break tool builds that only see the plugin API through this library.

## Test/build signals
The primary signal is successful configuration and linking of tools that depend on `MLIRPluginsLib`, especially `MLIROptLib`. Runtime plugin tests should verify that both pass and dialect plugin entry points can be resolved after linking this target.
