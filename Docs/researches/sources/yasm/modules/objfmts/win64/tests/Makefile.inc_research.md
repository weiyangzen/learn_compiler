# Research: sources/yasm/modules/objfmts/win64/tests/Makefile.inc

## Purpose
This build fragment wires the `sources/yasm/modules/objfmts/win64/tests` Win64 COFF module or test directory into the make-based build and distribution inventory.

## Important APIs/Data Structures
Important make/CMake entries include tests `TESTS += modules/objfmts/win64/tests/win64_test.sh`; distributed files `EXTRA_DIST += modules/objfmts/win64/tests/win64_test.sh`, `EXTRA_DIST += modules/objfmts/win64/tests/sce1.asm`, `EXTRA_DIST += modules/objfmts/win64/tests/sce1.hex`, `EXTRA_DIST += modules/objfmts/win64/tests/sce1-err.asm`, `EXTRA_DIST += modules/objfmts/win64/tests/sce1-err.errwarn`, `EXTRA_DIST += modules/objfmts/win64/tests/sce2.asm`, `EXTRA_DIST += modules/objfmts/win64/tests/sce2.hex`, `EXTRA_DIST += modules/objfmts/win64/tests/sce2-err.asm`, and 12 more; source/build declarations `EXTRA_DIST += modules/objfmts/win64/tests/win64_test.sh`, `EXTRA_DIST += modules/objfmts/win64/tests/sce1.asm`, `EXTRA_DIST += modules/objfmts/win64/tests/sce1.hex`, `EXTRA_DIST += modules/objfmts/win64/tests/sce1-err.asm`, `EXTRA_DIST += modules/objfmts/win64/tests/sce1-err.errwarn`, `EXTRA_DIST += modules/objfmts/win64/tests/sce2.asm`, `EXTRA_DIST += modules/objfmts/win64/tests/sce2.hex`, `EXTRA_DIST += modules/objfmts/win64/tests/sce2-err.asm`, and 12 more.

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
