# Research: sources/yasm/modules/objfmts/elf/tests/Makefile.inc

## Purpose
This Makefile fragment declares the core ELF object-format tests and includes architecture-specific ELF test fragments.

## Important APIs/Data Structures
The fragment appends `modules/objfmts/elf/tests/elf_test.sh` to `TESTS` and adds many `.asm`, `.hex`, `.errwarn`, and C fixture files to `EXTRA_DIST`. It also includes AMD64, x32, gas32, gas64, and gasx32 test makefiles.

## Control Flow
At makefile include time, the fragment registers the generic ELF test script and fixture distribution files, then includes subdirectory test fragments. There is no runtime behavior in the makefile itself.

## Dependencies
It depends on the parent test harness variable `TESTS`, packaging variable `EXTRA_DIST`, and the external `out_test.sh` style scripts referenced by the test shell files. It depends on the listed subdirectory makefile fragments existing at their relative paths.

## Integration Points
This file connects the ELF object-format implementation to regression tests for current-position expressions, overdefined sections, identity output, absolute sections, conditionals, globals, relocations, section alignment, shared-object style WRT forms, symbol type/size, visibility, NASM section names, and forced identifiers.

## Risks
The test suite is fixture-heavy; adding behavior without updating `.hex` or `.errwarn` files will fail byte comparisons. Because this file includes architecture-specific subtests, path drift in subdirectories can break the whole ELF test registration.

## Test/Build Signals
The direct signal is `elf_test.sh` being listed in `TESTS`. Distribution signals are the many `EXTRA_DIST` fixture entries and inclusion of AMD64/x32/GAS test fragments.
