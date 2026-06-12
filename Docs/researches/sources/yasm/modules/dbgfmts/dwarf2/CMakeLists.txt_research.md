# Research: sources/yasm/modules/dbgfmts/dwarf2/CMakeLists.txt

## Purpose
`CMakeLists.txt` registers the DWARF2 debug-format module for CMake builds.

## Important APIs/data structures
The key build macro is `YASM_ADD_MODULE(dbgfmt_dwarf2 ...)`. Its source list contains `dwarf2-dbgfmt.c`, `dwarf2-line.c`, `dwarf2-aranges.c`, and `dwarf2-info.c`.

## Control flow
During CMake configuration, this file contributes the DWARF2 module target or module metadata through `YASM_ADD_MODULE`. There is no conditional logic; all four implementation files are always part of the module when this CMake fragment is included.

## Dependencies
The file depends on the top-level Yasm CMake infrastructure defining `YASM_ADD_MODULE` and resolving source paths relative to `dbgfmts/dwarf2`.

## Integration points
It integrates the DWARF2 implementation into the CMake build, parallel to the automake-style `Makefile.inc`. Omitting any listed C file would break exported symbols declared in `dwarf2-dbgfmt.h` or module callbacks referenced by `dwarf2-dbgfmt.c`.

## Risks
The CMake and Makefile source lists must stay synchronized. Adding a new DWARF2 implementation file in one build system but not the other would create build skew.

## Test/build signals
The direct signal is that CMake builds can compile and link `dbgfmt_dwarf2` with all implementation files present.
