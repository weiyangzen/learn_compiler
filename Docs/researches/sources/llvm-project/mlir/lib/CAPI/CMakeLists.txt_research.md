# Research: sources/llvm-project/mlir/lib/CAPI/CMakeLists.txt

## Purpose
This CMake file is the root build coordinator for MLIR C API libraries. It defines `add_mlir_upstream_c_api_library`, records all C API targets in the global `MLIR_CAPI_LIBS` property, adds C API subdirectories, gates the ExecutionEngine C API, and optionally builds the aggregate `MLIR-C` dylib.

## Important APIs/data structures
Important CMake constructs are `set_property(GLOBAL APPEND PROPERTY MLIR_CAPI_LIBS)`, the wrapper function `add_mlir_upstream_c_api_library`, `add_subdirectory`, `if(MLIR_ENABLE_EXECUTION_ENGINE)`, `if(MLIR_BUILD_MLIR_C_DYLIB)`, `get_property`, `add_mlir_aggregate`, `target_link_options`, and visibility diagnostics.

## Control Flow
During configuration the wrapper function is defined first, subdirectories are added in a fixed order, ExecutionEngine is included only when enabled, and the aggregate shared library is built only when requested. Linux receives `-Wl,-exclude-libs,ALL`; other platforms warn if symbol visibility is not hidden.

## Dependencies
Dependencies are other CAPI subdirectories and their targets. The aggregate target depends on the global property accumulated by those subdirectories rather than a hard-coded source list.

## Integration Points
Every C API subdirectory in this work item relies on the wrapper function defined here. The optional `MLIR-C` shared library is the packaging integration point for consumers preferring one dylib over many component libraries.

## Risks
The primary risks are forgetting to use the wrapper for a new C API library, causing it to be omitted from `MLIR-C`; platform-specific export behavior; and option-gated code assuming ExecutionEngine is always present.

## Test/build signals
Signals are successful CMake configuration across option combinations, the global property containing expected C API targets, successful `MLIR-C` dylib link when enabled, and no missing subdirectory/target errors.

