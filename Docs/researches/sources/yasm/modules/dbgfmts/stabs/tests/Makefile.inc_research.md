# Research: sources/yasm/modules/dbgfmts/stabs/tests/Makefile.inc

## Purpose
This Automake test include registers the STABS regression test and its fixture artifacts.

## Important APIs/Data Structures
It appends `stabs_test.sh` to `TESTS` and adds the script, `stabs-elf.asm`, and `stabs-elf.hex` to `EXTRA_DIST`.

## Control Flow
The parent STABS makefile includes this file. Automake then discovers the shell test and packages the fixture files.

## Dependencies
It depends on the shared test infrastructure, the local shell script, and the expected `.hex` output existing under the same tests directory.

## Integration Points
This file connects `stabs-dbgfmt.c` behavior to the automated test suite.

## Risks
If expected output is not distributed, release builds cannot run the test. If `TESTS` is not updated, STABS debug generation may lose automated coverage.

## Test/Build Signals
`make check` should list and run `modules/dbgfmts/stabs/tests/stabs_test.sh`.
