# Research: sources/yasm/modules/dbgfmts/stabs/CMakeLists.txt

## Purpose
This CMake fragment registers the STABS debug-format module.

## Important APIs/Data Structures
It calls `YASM_ADD_MODULE(dbgfmt_stabs ...)` with `dbgfmts/stabs/stabs-dbgfmt.c`.

## Control Flow
CMake evaluates the module declaration and emits build rules for compiling the STABS implementation.

## Dependencies
It depends on the top-level CMake build defining `YASM_ADD_MODULE` and on the source path matching the repository layout.

## Integration Points
This file integrates STABS debug support into CMake builds, matching the Automake registration in the adjacent `Makefile.inc`.

## Risks
If omitted, CMake builds lack `dbgfmt_stabs` even when Automake builds include it. A mismatched module name would break generated module tables.

## Test/Build Signals
CMake builds should compile `dbgfmts/stabs/stabs-dbgfmt.c` and expose `dbgfmt_stabs`.
