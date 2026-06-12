# Research: sources/sparse/Makefile

## Purpose
This Makefile builds sparse libraries, command-line tools, optional tools, validation tests, installation targets, generated version metadata, and cleanup rules.

## Important APIs/data structures
Important variables include `VERSION`, `OS`, compiler tools, `CFLAGS`, install paths, `LIB_OBJS`, `PROGRAMS`, `INST_PROGRAMS`, `INST_MAN1`, `LIBS`, and feature-probe variables such as `HAVE_LIBXML`, `HAVE_SQLITE`, `HAVE_GTK`, and `HAVE_LLVM`. Target-specific variables like `c2xml-cflags` and `semind-ldlibs` attach optional dependency flags.

## Control flow
`all` builds `$(PROGRAMS)`, each program links its object with `libsparse.a`, and `libsparse.a` archives `$(LIB_OBJS)`. Compile rules use per-target cflags. Optional feature probes add tools only when dependencies are present. `check` runs validation, `selfcheck` runs sparse over objects, and `install` deploys binaries and man pages.

## Dependencies
It depends on GCC-compatible dependency generation, `pkg-config`, optional libxml2, sqlite3, GTK2/3, LLVM, and platform-specific `compat-$(OS).o`.

## Integration points
The Makefile is the central build orchestrator for all sparse C modules, optional tools such as `c2xml` and `test-inspect`, wrapper scripts such as `cgcc`, and validation.

## Risks
Feature detection occurs at make parse time and can silently disable tools with warnings. Generated `version.h` depends on git metadata. OS selection must match an available `compat-$(OS).c`.

## Test/build signals
`make all`, `make check`, `make selfcheck`, and optional tool inclusion are the main signals. Warnings about missing libxml, sqlite, GTK, or LLVM explain reduced build surface.
