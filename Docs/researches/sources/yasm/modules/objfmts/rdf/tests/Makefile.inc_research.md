# Research: sources/yasm/modules/objfmts/rdf/tests/Makefile.inc

## Purpose
This build fragment wires the `sources/yasm/modules/objfmts/rdf/tests` RDF/RDOFF module or test directory into the make-based build and distribution inventory.

## Important APIs/Data Structures
Important make/CMake entries include tests `TESTS += modules/objfmts/rdf/tests/rdf_test.sh`; distributed files `EXTRA_DIST += modules/objfmts/rdf/tests/rdf_test.sh`, `EXTRA_DIST += modules/objfmts/rdf/tests/rdfabs.asm`, `EXTRA_DIST += modules/objfmts/rdf/tests/rdfabs.errwarn`, `EXTRA_DIST += modules/objfmts/rdf/tests/rdfabs.hex`, `EXTRA_DIST += modules/objfmts/rdf/tests/rdfext.asm`, `EXTRA_DIST += modules/objfmts/rdf/tests/rdfext.hex`, `EXTRA_DIST += modules/objfmts/rdf/tests/rdfseg.asm`, `EXTRA_DIST += modules/objfmts/rdf/tests/rdfseg.hex`, and 12 more; source/build declarations `EXTRA_DIST += modules/objfmts/rdf/tests/rdf_test.sh`, `EXTRA_DIST += modules/objfmts/rdf/tests/rdfabs.asm`, `EXTRA_DIST += modules/objfmts/rdf/tests/rdfabs.errwarn`, `EXTRA_DIST += modules/objfmts/rdf/tests/rdfabs.hex`, `EXTRA_DIST += modules/objfmts/rdf/tests/rdfext.asm`, `EXTRA_DIST += modules/objfmts/rdf/tests/rdfext.hex`, `EXTRA_DIST += modules/objfmts/rdf/tests/rdfseg.asm`, `EXTRA_DIST += modules/objfmts/rdf/tests/rdfseg.hex`, and 12 more.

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
