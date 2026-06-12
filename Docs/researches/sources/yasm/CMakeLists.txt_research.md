# Research: sources/yasm/CMakeLists.txt

## Purpose
This is the top-level CMake build entry for Yasm, configuring project options, version generation, checks, subdirectories, and installation headers.

## Important APIs/Data Structures
Important CMake APIs/macros are `PROJECT`, `CMAKE_MINIMUM_REQUIRED`, `OPTION`, `INCLUDE`, `VERSION_GEN`, `INCLUDE_DIRECTORIES`, `ADD_SUBDIRECTORY`, and `INSTALL`. Key options are `BUILD_SHARED_LIBS`, `ENABLE_NLS`, and `YASM_BUILD_TESTS`.

## Control Flow
CMake sets policy compatibility, adds module search path, loads `YasmMacros` and `VersionGen`, enables testing when requested, defaults build type to Debug, computes `PACKAGE_VERSION`, runs configure checks, descends into tools/libyasm/modules/frontends, and installs public headers.

## Dependencies
Depends on CMake 2.4-era semantics, local modules under `cmake/modules`, `ConfigureChecks.cmake`, and child `CMakeLists.txt` files.

## Integration Points
Integrates the CMake build path with generated `config.h`, generated `libyasm-stdint.h`, version metadata, module builds, frontends, and install rules.

## Risks
Very old minimum CMake constraints limit modern features. The default Debug build type can surprise packagers. CMake and Autotools paths must stay behaviorally aligned.

## Test/Build Signals
Signals are successful CMake configure/generate, child target builds, `ctest` when tests are enabled, and header installation.
