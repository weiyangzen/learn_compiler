# Research: sources/yasm/frontends/yasm/Makefile.inc

## Purpose
This Automake fragment builds the main `yasm` executable, its manpage, and the generated `license.c` file used by the frontend.

## Important APIs/Data Structures
It appends `yasm` to `bin_PROGRAMS`, `yasm.1` to `dist_man_MANS`, declares conditional `BUILD_MAN` manpage generation via `XMLTO`, lists `yasm_SOURCES`, defines `license.c` generation using the `genstring` build tool, appends `license.c` to `BUILT_SOURCES` and `CLEANFILES`, links `yasm_LDADD = libyasm.a $(INTLLIBS)`, and distributes `yasm.xml`.

## Control Flow
Automake includes this fragment, builds `genstring`, uses it to transform `COPYING` into `license.c`, compiles `yasm.c` and option parsing sources, optionally regenerates `yasm.1` from XML, and links the executable against libyasm and gettext libraries.

## Dependencies
It depends on `COPYING`, `genstring$(EXEEXT)`, `frontends/yasm/yasm.xml`, `XMLTO` when manpage rebuilds are enabled, `libyasm.a`, and `$(INTLLIBS)`.

## Integration Points
This is the main Automake bridge between the generated license data, user-facing executable, manpage distribution, and the libyasm archive. Other frontend fragments rely on the same generated `license.c` convention.

## Risks
The generated `license.c` has global build-tree scope, so concurrent or partial builds must agree on that output. Manpage generation depends on optional tooling and is guarded by `BUILD_MAN`, but distribution still needs the XML source.

## Test/Build Signals
`make yasm`, `make yasm.1` with `BUILD_MAN`, `make clean`, and `make distcheck` validate the main behavior. Runtime smoke tests should cover `--version`, `--license`, assembly output, and error formatting.
