# Research: sources/llvm-project/openmp/runtime/src/CMakeLists.txt

## Purpose
This CMake file builds the actual `omp` runtime target, generated headers, i18n includes, platform source lists, aliases, install rules, and micro-test targets.

## Important APIs/Data Structures
- Key CMake functions/macros/targets referenced: `LIBOMP_HEADERS_INTDIR, LIBOMP_MESSAGE_CONVERTER_EXTRA_ARGS, LIBOMP_CXXFILES, LIBOMP_ASMFILES, LIBOMP_GNUASMFILES, LIBOMP_SOURCE_FILES, LIBOMP_LINKER_LANGUAGE, LIBOMP_PDB_NAME, LIBOMP_LIB_FILE, LIBOMP_SHARED_OUTPUT_NAME, LIBOMP_LIBRARY_DIR, LIBOMP_INCLUDE_DIR`.
- Important configuration variables include: `LIBOMP_AIX_SUFFIX, LIBOMP_ALIASES, LIBOMP_ARCH, LIBOMP_ASMFILES, LIBOMP_CONFIGURED_ASMFLAGS, LIBOMP_CONFIGURED_CXXFLAGS, LIBOMP_CONFIGURED_DEFINITIONS_FLAGS, LIBOMP_CONFIGURED_LDFLAGS, LIBOMP_CONFIGURED_LIBFLAGS, LIBOMP_COPY_EXPORTS, LIBOMP_CXXFILES, LIBOMP_DEFAULT_LIB_NAME, LIBOMP_DEFAULT_LIB_NAME_DBG, LIBOMP_DL_LIBS, LIBOMP_ENABLE_SHARED, LIBOMP_GDFLAGS, LIBOMP_GENERATED_DEF_FILE, LIBOMP_GENERATED_IMP_LIB_FILENAME`.
- Primary command families used: `add_custom_command, add_custom_target, add_library, configure_file, install`.
- Included helper modules: `ExtendPath, LibompExports, LibompMicroTests`.

## Control Flow
CMake evaluates this file during OpenMP runtime configuration. It derives or validates cache variables, conditionally enables languages or features, creates generated files/targets, and passes resulting paths and feature flags to child directories or parent scopes. Platform branches select different behavior for Unix, Windows, Apple, AIX, WebAssembly, ARM64X, and other architecture-specific cases when present.

## Dependencies
The file depends on the surrounding LLVM/OpenMP CMake variables, helper modules under `runtime/cmake`, generated source templates under `runtime/src/include` or module templates, Python tools for generated files when referenced, and compiler/linker feature checks from CMake.

## Integration Points
Its outputs feed the libomp runtime target, headers consumed by Clang and OpenMP tests, install/export layout, and OMPD/OMPT availability. Parent OpenMP CMake logic consumes variables placed in parent scope such as library/include directories and support toggles.

## Risks
CMake cache variables can persist across builds and mask changes. Cross-compilation, Windows import-library handling, architecture detection, and optional OMPT/OMPD/hwloc/profiling paths are sensitive to toolchain capabilities. Generated-file dependencies must be complete or incremental builds can use stale headers/modules.

## Test/Build Signals
Configuration success, generated headers/modules, and the `omp` target are the main build signals. Runtime-specific checks are added through `add_subdirectory(test)`, `add_subdirectory(unittests)`, or micro-test targets when those commands are present; failures typically appear during CMake configure, build, install, or lit test setup.
