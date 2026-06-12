# Research: sources/yasm/modules/dbgfmts/dwarf2/tests/passwin64/Makefile.inc

## Purpose
This Automake include registers the DWARF2 passwin64 test in the Yasm test suite and lists the files that must be distributed with the source tree.

## Important APIs/Data Structures
The file uses Automake variables: `TESTS` to add `dwarf2_passwin64_test.sh`, and `EXTRA_DIST` to package the shell driver, assembly fixture, expected warning file, and expected hex output.

## Control Flow
There is no runtime control flow. During build-system processing, the parent makefile includes this fragment, appends the test script to the test list, and appends all required fixture artifacts to distribution metadata.

## Dependencies
It depends on the parent build system defining `TESTS` and `EXTRA_DIST`, and on the named files existing under `modules/dbgfmts/dwarf2/tests/passwin64`.

## Integration Points
The include connects the passwin64 DWARF2 fixture to `make check`/Automake test discovery and to source distribution creation. The shell script then delegates to the shared `out_test.sh` comparison harness.

## Risks
If a fixture file is omitted from `EXTRA_DIST`, release tarballs can miss expected outputs or inputs. If the `TESTS` path is wrong, the passwin64 coverage silently drops from the automated suite.

## Test/Build Signals
Build signals are Automake successfully including the fragment and `make check` discovering `modules/dbgfmts/dwarf2/tests/passwin64/dwarf2_passwin64_test.sh`.
