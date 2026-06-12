# Research: sources/llvm-project/openmp/cmake/modules/LibompUtils.cmake

## Purpose
This module provides reusable CMake utility macros and functions for libomp and OpenMP subprojects: status/error messaging, conditional list appending, architecture naming, option validation, version extraction, string/list conversion, and meta-target registration.

## Important APIs/Data Structures
Important helpers include `libomp_say`, `libomp_warning_say`, `libomp_error_say`, `libomp_append`, `libomp_get_legal_arch`, `libomp_check_variable`, `libomp_get_build_number`, `libomp_get_legal_type`, `libomp_add_suffix`, `libomp_list_to_string`, `libomp_string_to_list`, and `openmp_register_meta_dep`.

## Control Flow
Most helpers are small conditional transformations. `libomp_append` validates argument count and supports unconditional, boolean, `IF_TRUE`, `IF_FALSE`, `IF_DEFINED`, and `IF_TRUE_1_0` modes. `libomp_get_build_number` scans `runtime/src/kmp_version.cpp` for `KMP_VERSION_BUILD`. `openmp_register_meta_dep` adds dependencies to the top-level `openmp` target when both sides exist.

## Dependencies
It depends on CMake list/string/message commands and caller-defined variables such as architecture booleans, `LIBOMP_ARCH`, and library-type flags.

## Integration Points
Included by top-level OpenMP CMake and consumed by libomp flag/build modules. `openmp_register_meta_dep` is the bridge from subdirectory targets to the aggregate `openmp` target.

## Risks
Macros operate in caller scope, so variable naming mistakes can have broad effects. `libomp_get_build_number` assumes a stable preprocessor define format.

## Test/Build Signals
Configuration messages, fatal errors from validation, and dependency presence on the `openmp` meta-target are the main observable signals.
