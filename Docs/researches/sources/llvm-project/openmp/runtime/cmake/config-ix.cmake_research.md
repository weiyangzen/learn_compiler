# Research: sources/llvm-project/openmp/runtime/cmake/config-ix.cmake

## Purpose
This CMake file performs CMake compile/link/feature checks that decide which libomp features are available on the current platform.

## Important APIs/Data Structures
- Key CMake functions/macros/targets referenced: `libomp_check_version_symbols, libomp_check_architecture_flag, source_code, version_script_source, CMAKE_REQUIRED_FLAGS, retval, LIBOMP_HAVE_SAFESEH_MASM_FLAG, LIBOMP_HAVE_COFF_MASM_FLAG, CMAKE_REQUIRED_LIBRARIES, OLD_CMAKE_REQUIRED_FLAGS, CMAKE_REQUIRED_DEFINITIONS, LIBOMP_HAVE_VERSION_SYMBOLS`.
- Important configuration variables include: `LIBOMP_ARCH, LIBOMP_HAVE_ADAPTIVE_LOCKS, LIBOMP_HAVE_ALIGNED_ALLOC, LIBOMP_HAVE_ARCH_SSE2_FLAG, LIBOMP_HAVE_AS_NEEDED_FLAG, LIBOMP_HAVE_ATTRIBUTE_RTM, LIBOMP_HAVE_ATTRIBUTE_WAITPKG, LIBOMP_HAVE_COFF_MASM_FLAG, LIBOMP_HAVE_DIAG_DISABLE_177_FLAG, LIBOMP_HAVE_EHSC_FLAG, LIBOMP_HAVE_EXTENDED_FLOAT_TYPES_FLAG, LIBOMP_HAVE_FALIGN_STACK_FLAG, LIBOMP_HAVE_FNO_EXCEPTIONS_FLAG, LIBOMP_HAVE_FNO_RTTI_FLAG, LIBOMP_HAVE_FTLS_MODEL_FLAG, LIBOMP_HAVE_GS_FLAG, LIBOMP_HAVE_HWLOC, LIBOMP_HAVE_HWLOC_H`.
- Primary command families used: `check_c_compiler_flag, check_c_source_compiles, check_cxx_compiler_flag, check_cxx_source_compiles, check_include_file, check_library_exists, check_symbol_exists`.
- Included helper modules: `CheckCCompilerFlag, CheckCSourceCompiles, CheckCXXCompilerFlag, CheckCXXSourceCompiles, CheckIncludeFile, CheckIncludeFiles, CheckLibraryExists, CheckSymbolExists, LLVMCheckCompilerLinkerFlag`.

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
