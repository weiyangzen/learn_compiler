# Research: sources/yasm/modules/dbgfmts/CMakeLists.txt

## Purpose
This CMake fragment includes the CMake build definitions for each debug-format module under `modules/dbgfmts`.

## Important APIs/Data Structures
- The file has four `INCLUDE(...)` statements for `codeview`, `dwarf2`, `null`, and `stabs` debug-format module subdirectories.
- No C/C++ APIs or data structures are declared here.

## Control Flow
When the parent build processes this file, CMake immediately descends into each listed debug-format fragment. The included fragments are responsible for registering module sources and module metadata with the build system.

## Dependencies
It depends on the existence of `dbgfmts/codeview/CMakeLists.txt`, `dbgfmts/dwarf2/CMakeLists.txt`, `dbgfmts/null/CMakeLists.txt`, and `dbgfmts/stabs/CMakeLists.txt`, and on parent CMake macros being available to those included files.

## Integration Points
This is the aggregation point that brings debug-format modules into the CMake-based Yasm build. For the listed CodeView files, it reaches `dbgfmts/codeview/CMakeLists.txt`, which registers the CodeView source files.

## Risks
- Missing or renamed child CMake fragments will fail configuration.
- Adding a new debug format requires updating this aggregator, otherwise the module will not participate in CMake builds.
- Include order may matter if child fragments append to shared variables or depend on prior module setup.

## Test/Build Signals
The primary signal is CMake configuration success and module registration. A build that compiles the debug-format sources confirms the included fragments were found and processed.
