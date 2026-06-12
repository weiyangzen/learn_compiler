# Research: sources/llvm-project/orc-rt/CMakeLists.txt

## Purpose
Top-level CMake configuration for the ORC runtime project.

## Important APIs/Data Structures
Defines project `OrcRT`, CMake module paths, options such as `ORC_RT_INCLUDE_DOCS`, `ORC_RT_ENABLE_RTTI`, `ORC_RT_ENABLE_EXCEPTIONS`, `ORC_RT_INCLUDE_TESTS`, compile flags, source/binary directory variables, and generated `orc-rt-c/config.h`.

## Control Flow
Configures CMake policy/modules, declares C/C++/ASM project languages, sets C++17, translates RTTI/exceptions options into compiler flags, generates the config header, and conditionally adds `docs`, `include`, `lib`, `tools`, `test`, and `unittests`.

## Dependencies
Depends on LLVM common CMake utilities, GNU install directories, runtimes CMake modules, and `LLVM_INCLUDE_TESTS` when choosing the default test setting.

## Integration Points
Can be built standalone or as part of LLVM runtimes. The generated config header is included by C++ ORC runtime headers such as `orc-rt/Error.h`.

## Risks
`-frtti`, `-fno-rtti`, `-fexceptions`, and `-fno-exceptions` are appended unconditionally based on options and may not be valid for every compiler. Tests default to a parent LLVM variable that may be unset in unusual standalone configurations.

## Test/Build Signals
Successful configuration should generate `include/orc-rt-c/config.h` and add runtime, tool, and optionally test subdirectories.
