# Research: sources/llvm-project/polly/unittests/CMakeLists.txt

## Purpose
This CMake file wires Polly unit tests for `sources/llvm-project/polly/unittests` into the LLVM build. It declares test targets, source files, and/or child directories that make compiled Polly tests visible to the build system.

## Important APIs/Data Structures
Important CMake interfaces include commands `add_custom_target`, `set_target_properties`, `function`, `if`, `add_unittest`, `else`, `add_executable`, `target_link_libraries`, `add_dependencies`, `endif`, `set_property`, `endfunction`, plus 1 more, unit-test targets `test_dirname`, source entries `file1.cpp`, `file2.cpp`, and subdirectories `Isl`, `Flatten`, `DeLICM`, `ScheduleOptimizer`, `Support`.

## Control Flow
CMake evaluates this file during configuration, registers targets or child directories, and later the generated build invokes the compiler/linker for the listed unit-test sources. There is no runtime control flow in the file itself.

## Dependencies
Dependencies are the parent Polly/LLVM CMake macros, the named source files, and linked libraries implied by `add_polly_unittest` and surrounding target configuration.

## Integration Points
Integration point is the Polly unittests tree: parent `CMakeLists.txt` includes subdirectories, and these declarations determine which compiled tests participate in build and test invocations.

## Risks
Risks include omitting a source file from the target, stale subdirectory names, or relying on macros that change in the parent build. Since this is build glue, errors surface as configure failures or missing tests rather than optimizer regressions.

## Test/Build Signals
Build signal is successful CMake configure/generate plus compilation of declared target(s). Test signal is the resulting Polly unit-test executable being discoverable and runnable by LLVM test infrastructure.
