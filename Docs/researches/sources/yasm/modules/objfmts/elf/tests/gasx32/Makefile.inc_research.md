# Research: sources/yasm/modules/objfmts/elf/tests/gasx32/Makefile.inc

## Purpose
This build fragment wires the `sources/yasm/modules/objfmts/elf/tests/gasx32` ELF module or test directory into the make-based build and distribution inventory.

## Important APIs/Data Structures
Important make/CMake entries include tests `TESTS += modules/objfmts/elf/tests/gasx32/elf_gasx32_test.sh`; distributed files `EXTRA_DIST += modules/objfmts/elf/tests/gasx32/elf_gasx32_test.sh`, `EXTRA_DIST += modules/objfmts/elf/tests/gasx32/crosssect.asm`, `EXTRA_DIST += modules/objfmts/elf/tests/gasx32/crosssect.hex`, `EXTRA_DIST += modules/objfmts/elf/tests/gasx32/elf_gasx32_curpos.asm`, `EXTRA_DIST += modules/objfmts/elf/tests/gasx32/elf_gasx32_curpos.hex`, `EXTRA_DIST += modules/objfmts/elf/tests/gasx32/elf_gasx32_reloc.asm`, `EXTRA_DIST += modules/objfmts/elf/tests/gasx32/elf_gasx32_reloc.hex`, `EXTRA_DIST += modules/objfmts/elf/tests/gasx32/elf_gasx32_ssym.asm`, and 1 more; source/build declarations `EXTRA_DIST += modules/objfmts/elf/tests/gasx32/elf_gasx32_test.sh`, `EXTRA_DIST += modules/objfmts/elf/tests/gasx32/crosssect.asm`, `EXTRA_DIST += modules/objfmts/elf/tests/gasx32/crosssect.hex`, `EXTRA_DIST += modules/objfmts/elf/tests/gasx32/elf_gasx32_curpos.asm`, `EXTRA_DIST += modules/objfmts/elf/tests/gasx32/elf_gasx32_curpos.hex`, `EXTRA_DIST += modules/objfmts/elf/tests/gasx32/elf_gasx32_reloc.asm`, `EXTRA_DIST += modules/objfmts/elf/tests/gasx32/elf_gasx32_reloc.hex`, `EXTRA_DIST += modules/objfmts/elf/tests/gasx32/elf_gasx32_ssym.asm`, and 1 more.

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
