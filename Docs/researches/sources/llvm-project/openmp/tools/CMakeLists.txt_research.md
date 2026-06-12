# Research: sources/llvm-project/openmp/tools/CMakeLists.txt

## Purpose

add the top-level OpenMP tool subdirectories to the build so Archer, CMake helper modules, OMPT multiplexing, and omptest are configured from one entry point.

## Important APIs and Data Structures

The file consists of four `add_subdirectory()` calls: `archer`, `Modules`, `multiplex`, and `omptest`. Each subdirectory owns its own targets or installation rules, so this file is the dispatch point rather than a target definition site.

## Control Flow

CMake processes the subdirectories in source order. Archer may build the OMPT/TSan tool and tests, `Modules` installs helper CMake modules such as `FindOpenMPTarget.cmake`, `multiplex` conditionally exposes the OMPT multiplexing helper, and `omptest` is handed off to its own build logic.

## Dependencies

CMake commands/functions: `add_subdirectory`, `add_subdirectory`, `add_subdirectory`, `add_subdirectory`. The dependencies are the presence of those subdirectories and the CMake variables they consume from the wider OpenMP build.

## Integration Points

This integrates the OpenMP tools tree with the broader OpenMP/LLVM CMake build. It does not register tests directly, but the descended `archer` and other tool directories can add targets, install rules, and lit suites.

## Risks

Adding, removing, or reordering subdirectories changes which tool targets are visible to the build. Because this file has no guards, any missing subdirectory or incompatible child CMake logic will fail configuration for the whole tools entry point.

## Test and Build Signals

Build signal is successful CMake configuration through all four child directories. Downstream signals include availability of Archer targets/tests, installed OpenMP CMake modules, multiplex targets when OMPT is enabled, and omptest targets from its subdirectory.
