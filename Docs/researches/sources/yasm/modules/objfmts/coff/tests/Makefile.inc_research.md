# Research: sources/yasm/modules/objfmts/coff/tests/Makefile.inc

## Purpose
Registers the COFF regression script and distributes COFF test fixtures and golden outputs.

## Important APIs/Data Structures
Uses Automake `TESTS` and `EXTRA_DIST`. Lists `coff_test.sh`, assembly and C fixtures, expected `.hex` outputs, and an expected diagnostic file for `x86id`.

## Control Flow
No runtime flow. The fragment appends test and distribution entries when included by the COFF Makefile.

## Dependencies
Depends on the test files under `modules/objfmts/coff/tests` and on the top-level Automake test infrastructure.

## Integration Points
Included by `modules/objfmts/coff/Makefile.inc`, making COFF tests part of `make check`.

## Risks
Manual fixture enumeration can drift from files on disk. The listed `x86id` files are not part of this work item but are still part of the make fragment's contract.

## Test/Build Signals
`make check` should run `coff_test.sh`; release archives should include every listed fixture and golden file.
