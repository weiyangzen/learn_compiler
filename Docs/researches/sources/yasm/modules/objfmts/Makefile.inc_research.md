# Research: sources/yasm/modules/objfmts/Makefile.inc

## Purpose
This Automake aggregation file includes object-format build fragments, distributes object-format metadata, and defines a generated manpage target.

## Important APIs/Data Structures
It appends multiple child `Makefile.inc` files to `EXTRA_DIST`, includes the child fragments, adds `yasm_objfmts.7` to `notrans_dist_man_MANS`, and conditionally builds the manpage from `modules/objfmts/yasm_objfmts.xml` with `XMLTO`.

## Control Flow
Automake includes this file, then it includes each object-format child makefile in sequence. If `BUILD_MAN` is set, the manpage rule transforms XML documentation into a manpage.

## Dependencies
It depends on Automake variables, child object-format make includes, `XMLTO` for manpage generation, and the XML source file.

## Integration Points
This is the Automake hub for object formats. It brings the bin object format and its tests into the build via `modules/objfmts/bin/Makefile.inc`.

## Risks
It includes win32/win64 make fragments while the CMake aggregator comments them out, so build-system parity can drift. A broken child include can block the whole object-format make integration.

## Test/Build Signals
Automake builds should process `modules/objfmts/bin/Makefile.inc` and include binary object-format tests in `make check`.
