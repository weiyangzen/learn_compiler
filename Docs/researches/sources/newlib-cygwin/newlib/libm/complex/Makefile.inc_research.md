# Research: sources/newlib-cygwin/newlib/libm/complex/Makefile.inc

## Purpose
`Makefile.inc` enumerates the complex-number sources that are compiled into newlib `libm`, split by double, float, and long-double precision groups. It also registers generated documentation outputs and the complex chapter file.

## Important APIs/Data Structures
- `%C%_src`, `%C%_fsrc`, and `%C%_lsrc` are make variables holding double, float, and long-double complex source lists.
- `libm_a_SOURCES` is extended with all three source groups.
- `LIBM_CHEWOUT_FILES` and `LIBM_CHAPTERS` connect the same directory to newlib documentation generation.

## Control Flow
During makefile inclusion, `%D%` and `%C%` are expanded by the surrounding build system. The file appends source lists to the libm archive inputs, then appends documentation `.def` outputs and the `complex.tex` chapter to the documentation build variables.

## Dependencies
The file depends on the surrounding newlib automake/make include conventions that define `%C%`, `%D%`, `libm_a_SOURCES`, `LIBM_CHEWOUT_FILES`, and `LIBM_CHAPTERS`. The source entries must correspond to files in the complex libm directory.

## Integration Points
This include is the build manifest for the complex subset. Adding, removing, or renaming a complex implementation must be mirrored here or the symbol/documentation will diverge from the source tree.

## Risks
- Missing a file from the proper precision list can produce unresolved public C99 complex functions.
- Documentation variables can drift from implementation files, leaving generated manuals stale.
- Because the lists are hand-maintained, duplicate or misplaced precision entries are easy to introduce during refactors.

## Test/Build Signals
- A full libm archive build should show all listed complex objects compiled once.
- Documentation generation should find every listed `.def` target and `complex.tex`.
- Link tests that reference representative double, float, and long-double complex symbols catch manifest omissions.
