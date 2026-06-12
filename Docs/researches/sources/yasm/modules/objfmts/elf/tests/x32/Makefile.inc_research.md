# Research: sources/yasm/modules/objfmts/elf/tests/x32/Makefile.inc

## Purpose
This build fragment wires the `sources/yasm/modules/objfmts/elf/tests/x32` ELF module or test directory into the make-based build and distribution inventory.

## Important APIs/Data Structures
Important make/CMake entries include tests `TESTS += modules/objfmts/elf/tests/x32/elf_x32_test.sh`; distributed files `EXTRA_DIST += modules/objfmts/elf/tests/x32/elf_x32_test.sh`, `EXTRA_DIST += modules/objfmts/elf/tests/x32/elf-rip.asm`, `EXTRA_DIST += modules/objfmts/elf/tests/x32/elf-rip.hex`, `EXTRA_DIST += modules/objfmts/elf/tests/x32/elfsox32.asm`, `EXTRA_DIST += modules/objfmts/elf/tests/x32/elfsox32.hex`, `EXTRA_DIST += modules/objfmts/elf/tests/x32/gotpcrel.asm`, `EXTRA_DIST += modules/objfmts/elf/tests/x32/gotpcrel.hex`, `EXTRA_DIST += modules/objfmts/elf/tests/x32/multiplefixup.asm`, and 1 more; source/build declarations `EXTRA_DIST += modules/objfmts/elf/tests/x32/elf_x32_test.sh`, `EXTRA_DIST += modules/objfmts/elf/tests/x32/elf-rip.asm`, `EXTRA_DIST += modules/objfmts/elf/tests/x32/elf-rip.hex`, `EXTRA_DIST += modules/objfmts/elf/tests/x32/elfsox32.asm`, `EXTRA_DIST += modules/objfmts/elf/tests/x32/elfsox32.hex`, `EXTRA_DIST += modules/objfmts/elf/tests/x32/gotpcrel.asm`, `EXTRA_DIST += modules/objfmts/elf/tests/x32/gotpcrel.hex`, `EXTRA_DIST += modules/objfmts/elf/tests/x32/multiplefixup.asm`, and 1 more.

## Control Flow
The fragment is included by a higher-level build file. It contributes variables or CMake module declarations; no runtime control flow exists beyond build-system evaluation order.

## Dependencies
Depends on the surrounding Yasm build system conventions, relative module paths, and the fixture/source files named in this fragment.

## Integration Points
Integration point is the parent build aggregator, which consumes these declarations to compile modules, distribute fixtures, and register shell tests.

## Risks
Omitting a fixture from distribution or a script from `TESTS` can make local builds pass while release archives or CI miss coverage.

## Test/Build Signals
Build-system configuration should include the listed sources/tests without missing-file errors; test runners should discover any `TESTS +=` scripts declared here.
