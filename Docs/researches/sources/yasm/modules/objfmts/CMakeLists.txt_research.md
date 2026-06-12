# Research: sources/yasm/modules/objfmts/CMakeLists.txt

## Purpose
This CMake aggregation file includes object-format module definitions.

## Important APIs/Data Structures
It includes CMake fragments for `dbg`, `bin`, `elf`, `coff`, `macho`, `rdf`, and `xdf`. `win32` and `win64` includes are present but commented out.

## Control Flow
CMake evaluates each `INCLUDE(...)` in order, causing each object-format submodule to register its sources and module names.

## Dependencies
It depends on each included path existing and on the top-level CMake configuration defining any macros those child files require.

## Integration Points
This file determines which object formats are present in CMake builds. The `bin` include is the relevant child for this work item's binary object-format sources and tests.

## Risks
Commented-out formats are excluded from CMake even if Automake includes them. Any missing child include removes an entire object-format family from CMake builds.

## Test/Build Signals
CMake configure should process the listed subdirectories and register at least `objfmt_bin` from `objfmts/bin/CMakeLists.txt`.
