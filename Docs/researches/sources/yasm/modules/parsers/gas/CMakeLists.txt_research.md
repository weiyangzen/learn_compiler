# Research: sources/yasm/modules/parsers/gas/CMakeLists.txt

## Purpose
Declares this module directory to the CMake build so its object-format or parser sources are compiled into the Yasm module set.

## Important APIs/Data Structures
Important make/CMake entries include tests none listed; distributed files none listed; source/build declarations `parsers/gas/gas-parser.c`, `parsers/gas/gas-parse.c`, `parsers/gas/gas-parse-intel.c`.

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
