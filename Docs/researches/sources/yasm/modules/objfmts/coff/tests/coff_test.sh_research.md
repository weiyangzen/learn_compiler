# Research: sources/yasm/modules/objfmts/coff/tests/coff_test.sh

## Purpose
Thin shell wrapper that delegates COFF object-format regression execution to the shared `out_test.sh` harness.

## Important APIs/Data Structures
Calls `${srcdir}/out_test.sh` with suite name `coff_test`, fixture directory `modules/objfmts/coff/tests`, description `coff objfmt`, Yasm flags `-f coff`, and extension `.o`.

## Control Flow
Runs one command and exits with that command's status.

## Dependencies
Depends on `srcdir`, `out_test.sh`, the built `yasm` used by the shared harness, and golden files in the COFF tests directory.

## Integration Points
Registered in COFF `tests/Makefile.inc` as an Automake test.

## Risks
Any change to shared harness argument semantics affects this file. It also only tests `-f coff`, not the Win32/Win64 aliases.

## Test/Build Signals
Passing means `out_test.sh` returns zero after assembling and comparing COFF fixtures.
