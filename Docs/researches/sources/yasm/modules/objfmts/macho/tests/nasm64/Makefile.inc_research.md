# Research: sources/yasm/modules/objfmts/macho/tests/nasm64/Makefile.inc

## Purpose
This build fragment wires the `sources/yasm/modules/objfmts/macho/tests/nasm64` Mach-O module or test directory into the make-based build and distribution inventory.

## Important APIs/Data Structures
Important make/CMake entries include tests `TESTS += modules/objfmts/macho/tests/nasm64/macho64_test.sh`; distributed files `EXTRA_DIST += modules/objfmts/macho/tests/nasm64/nasm-macho64-pic.asm`, `EXTRA_DIST += modules/objfmts/macho/tests/nasm64/nasm-macho64-pic.hex`, `EXTRA_DIST += modules/objfmts/macho/tests/nasm64/macho64_test.sh`, `EXTRA_DIST += modules/objfmts/macho/tests/nasm64/machotest64.c`, `EXTRA_DIST += modules/objfmts/macho/tests/nasm64/machotest64.asm`, `EXTRA_DIST += modules/objfmts/macho/tests/nasm64/machotest64.hex`, `EXTRA_DIST += modules/objfmts/macho/tests/nasm64/macho-reloc64-err.asm`, `EXTRA_DIST += modules/objfmts/macho/tests/nasm64/macho-reloc64-err.errwarn`; source/build declarations `EXTRA_DIST += modules/objfmts/macho/tests/nasm64/nasm-macho64-pic.asm`, `EXTRA_DIST += modules/objfmts/macho/tests/nasm64/nasm-macho64-pic.hex`, `EXTRA_DIST += modules/objfmts/macho/tests/nasm64/macho64_test.sh`, `EXTRA_DIST += modules/objfmts/macho/tests/nasm64/machotest64.c`, `EXTRA_DIST += modules/objfmts/macho/tests/nasm64/machotest64.asm`, `EXTRA_DIST += modules/objfmts/macho/tests/nasm64/machotest64.hex`, `EXTRA_DIST += modules/objfmts/macho/tests/nasm64/macho-reloc64-err.asm`, `EXTRA_DIST += modules/objfmts/macho/tests/nasm64/macho-reloc64-err.errwarn`.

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
