# Research: sources/yasm/modules/listfmts/CMakeLists.txt

## Purpose
This CMake fragment includes the NASM listing-format module definition.

## Important APIs/Data Structures
It uses CMake `INCLUDE(listfmts/nasm/CMakeLists.txt)`.

## Control Flow
CMake evaluates this file, then immediately evaluates the nested NASM list-format CMake file.

## Dependencies
It depends on the nested path existing and on the top-level build including this listfmts directory.

## Integration Points
This is the CMake aggregation point for listing-format modules in this subset.

## Risks
Only the NASM list format is included here. Adding list formats elsewhere without updating this aggregator would omit them from CMake builds.

## Test/Build Signals
CMake configure should proceed into `listfmts/nasm/CMakeLists.txt` and register `listfmt_nasm`.
