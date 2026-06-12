# Research: sources/yasm/libyasm/tests/Makefile.inc

## Purpose

`Makefile.inc` registers libyasm unit tests, assembly-output fixtures, expected `.hex` files, and expected error/warning files for the build system.

## Important APIs/Data Structures

The file appends to Automake variables `TESTS`, `EXTRA_DIST`, `check_PROGRAMS`, and per-program `_SOURCES`/`_LDADD`. C unit tests include bitvector, float number, LEB128, split path, combined path, and uncstring programs; `libyasm_test.sh` drives assembly fixtures.

## Control Flow

During `make check`, the listed C programs are built against `libyasm.a` and run, and the shell harness runs the assembly-output comparisons. `EXTRA_DIST` ensures source fixtures and expected outputs are shipped.

## Dependencies

It depends on Automake variable conventions, `libyasm.a`, `$(INTLLIBS)`, `out_test.sh`, and the fixture files named in the same directory.

## Integration Points

This is the build/test manifest tying the listed assembly and C tests to libyasm's check target.

## Risks

Adding a fixture without its expected output or without `EXTRA_DIST` coverage can make local tests pass but distribution checks fail. The manifest includes files beyond this work item, so editing it would affect broader test coverage.

## Test and Build Signals

Signals are `make check` building all `check_PROGRAMS`, `libyasm_test.sh` returning success, and source distributions containing every referenced fixture and expected result.
