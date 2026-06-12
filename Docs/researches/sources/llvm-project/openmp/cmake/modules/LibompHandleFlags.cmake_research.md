# Research: sources/llvm-project/openmp/cmake/modules/LibompHandleFlags.cmake

## Purpose
This module assembles libomp-specific compiler, assembler, linker, library, Fortran, and Windows definition-generator flags from detected capabilities and user-provided override variables.

## Important APIs/Data Structures
Key functions are `libomp_setup_flags`, `libomp_get_cxxflags`, `libomp_get_asmflags`, `libomp_get_ldflags`, `libomp_get_libflags`, `libomp_get_fflags`, and `libomp_get_gdflags`. They use helper macros from `LibompUtils.cmake`, especially `libomp_append`, `libomp_list_to_string`, and `libomp_string_to_list`.

## Control Flow
Each getter builds a local list, conditionally appends flags based on `LIBOMP_HAVE_*`, architecture variables, platform variables, build type, and options, appends user overrides, normalizes duplicates/empty values, and returns the final value to the caller's scope. Link flags choose export version scripts differently for unit tests.

## Dependencies
It depends on extensive libomp feature-detection variables, architecture booleans such as `IA32`, `INTEL64`, and `MIC`, platform variables, thread libraries, and optional `hwloc`.

## Integration Points
Runtime CMake files call these functions to produce target compile and link options for libomp libraries and tests.

## Risks
Many conditions are platform-specific. Incorrect architecture detection can add incompatible flags such as `-m32`, `/arch:SSE2`, or `-mmic`.

## Test/Build Signals
The signal is in generated target command lines and whether compiler/linker invocation succeeds for the selected libomp configuration.
