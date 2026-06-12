# Research: sources/llvm-project/runtimes/cmake/Modules/HandleFlags.cmake

## Purpose

`HandleFlags.cmake` provides reusable CMake macros for checking, mangling, appending, removing, and conditionally defining compiler and linker flags for runtime builds.

## Important APIs and Data Structures

Important macros/functions are `mangle_name()`, `remove_flags()`, `check_flag_supported()`, `append_flags()`, `append_flags_if()`, `append_flags_if_supported()`, `define_if()`, `define_if_not()`, `config_define_if()`, `config_define()`, `split_list()`, and `target_add_compile_flags_if_supported()`.

## Control Flow

Callers pass flags or conditions. The module converts flag spelling into cache-safe variable names, uses `check_cxx_compiler_flag()` for support probes, then updates CMake flag variables, target compile options, preprocessor definitions, or config header variables.

## Dependencies

It depends on CMake's `CheckCXXCompilerFlag` module and standard CMake target/variable commands.

## Integration Points

Runtime CMake modules such as `WarningFlags.cmake` include this file to add warning flags without duplicating feature-check boilerplate.

## Risks

`append_flags()` appends each value twice, so callers must know whether that is intentional for their use. `remove_flags()` performs raw string replacement, which can accidentally alter substrings inside other flags.

## Test and Build Signals

Signals include CMake checks setting `CXX_SUPPORTS_*_FLAG`, targets receiving only supported flags, and generated runtime builds compiling with the intended warning/definition policy.
