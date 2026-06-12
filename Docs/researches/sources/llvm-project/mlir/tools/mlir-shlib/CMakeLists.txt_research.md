# Research: sources/llvm-project/mlir/tools/mlir-shlib/CMakeLists.txt

## Purpose
This CMake file builds the aggregate shared `MLIR` library when platform and LLVM configuration allow it.

## Important APIs/data structures
- Early `return()` skips the target when `LLVM_ENABLE_PIC` is off or the compiler is MSVC.
- Global properties `MLIR_STATIC_LIBS` and `MLIR_LLVM_LINK_COMPONENTS` provide library/object inputs.
- `_OBJECTS` collects object-library objects for non-Xcode generators; `_DEPS` uses `-force_load` on Xcode.
- `add_mlir_library(MLIR SHARED EXCLUDE_FROM_LIBMLIR ...)` creates the shared library when `LLVM_BUILD_LLVM_DYLIB` is enabled.

## Control flow
CMake exits early for unsupported configurations, gathers/deduplicates MLIR libraries and LLVM components, converts each MLIR static library into object inputs or Xcode force-load dependencies, optionally sets install-with-toolchain behavior, and creates the shared `MLIR` target if LLVM dylib building is enabled.

## Dependencies
It depends on global MLIR CMake properties, object library targets named `obj.<lib>`, LLVM pthread library, and LLVM dylib/PIC settings.

## Integration points
This file is the aggregation point for `libMLIR.so`-style builds. It intentionally uses an empty source file plus object inputs to satisfy CMake and gather MLIR libraries.

## Risks
Shared-library construction is skipped in several configurations. Xcode cannot use object libraries here, so it follows a different force-load path. Public library dependencies are intentionally not appended because that pattern caused MLIR problems.

## Test/build signals
Successful eligible configuration creates target `MLIR`; in ineligible configurations the file returns without creating it. `mlir_check_all_link_libraries(MLIR)` validates the final shared library target when present.
