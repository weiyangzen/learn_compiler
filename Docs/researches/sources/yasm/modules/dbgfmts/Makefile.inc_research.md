# Research: sources/yasm/modules/dbgfmts/Makefile.inc

## Purpose
`Makefile.inc` is the Automake-side aggregator for debug-format modules and debug-format manual-page distribution.

## Important APIs/Data Structures
- `EXTRA_DIST` entries distribute child debug-format `Makefile.inc` files and `yasm_dbgfmts.xml`.
- `include` statements pull in `codeview`, `dwarf2`, `null`, and `stabs` module source definitions.
- `notrans_dist_man_MANS` registers the generated `yasm_dbgfmts.7` manual page.
- The conditional `if BUILD_MAN` rule runs `$(XMLTO)` to produce the man page from XML.

## Control Flow
Automake reads this fragment, records distribution files, includes each child module fragment, adds the man page to distribution, and conditionally defines a build rule for the manual page.

## Dependencies
It depends on Automake variables such as `EXTRA_DIST`, `libyasm_a_SOURCES`, `YASM_MODULES`, `notrans_dist_man_MANS`, `BUILD_MAN`, `XMLTO`, `top_builddir`, and `srcdir` being defined by the surrounding build. It also depends on the child `Makefile.inc` files and `modules/dbgfmts/yasm_dbgfmts.xml`.

## Integration Points
This file ensures debug-format modules are compiled in the Automake build path. The listed CodeView Automake fragment is included from here and contributes `cv-dbgfmt.c`, `cv-symline.c`, `cv-type.c`, and `cv-dbgfmt.h`.

## Risks
- CMake and Automake module lists can drift if one aggregator is updated without the other.
- Manual generation depends on XML tooling only when `BUILD_MAN` is enabled.
- Distribution-only entries do not imply compilation; module source registration lives in child includes.

## Test/Build Signals
Signals include successful `make` configuration, source distribution containing all child fragments and XML docs, successful man-page generation when `BUILD_MAN` is set, and compilation of each included debug-format module in Automake builds.
