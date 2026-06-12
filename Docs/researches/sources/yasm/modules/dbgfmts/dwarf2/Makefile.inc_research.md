# Research: sources/yasm/modules/dbgfmts/dwarf2/Makefile.inc

## Purpose
`Makefile.inc` wires the DWARF2 debug-format module into the automake-style Yasm build and includes its tests.

## Important APIs/data structures
It appends `dwarf2-dbgfmt.h`, `dwarf2-dbgfmt.c`, `dwarf2-line.c`, `dwarf2-aranges.c`, and `dwarf2-info.c` to `libyasm_a_SOURCES`. It appends `dbgfmt_dwarf2` to `YASM_MODULES`. It adds and includes the DWARF2 tests make fragment.

## Control flow
When included by the parent build, this file extends library source lists, registers the module name, marks the tests fragment for distribution, and includes `modules/dbgfmts/dwarf2/tests/Makefile.inc`.

## Dependencies
It depends on parent make variables such as `libyasm_a_SOURCES`, `YASM_MODULES`, and `EXTRA_DIST`. It also depends on the tests fragment existing at the stated relative path.

## Integration points
This is the automake counterpart to the DWARF2 `CMakeLists.txt`. It connects the C implementation files with module discovery and test registration, ensuring `yasm_dwarf2_LTX_dbgfmt` can be linked into the library.

## Risks
Build-list drift against CMake is the main risk. Another risk is forgetting the header in distribution sources, which can break generated release tarballs even if local builds pass.

## Test/build signals
A correct automake build should compile all DWARF2 implementation files, expose `dbgfmt_dwarf2` as a module, and include the gen64/pass32/pass64/passwin64 test groups through the nested tests include.
