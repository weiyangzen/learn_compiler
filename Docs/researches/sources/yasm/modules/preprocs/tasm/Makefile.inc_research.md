# Research: sources/yasm/modules/preprocs/tasm/Makefile.inc

## Purpose
Includes TASM preprocessor tests in the build distribution and test suite.

## Important APIs/Data Structures
Distributes `modules/preprocs/tasm/tests/Makefile.inc` and includes that test fragment.

## Control Flow
The parent makefile reads this fragment, then reads the nested tests fragment to register TASM tests.

## Dependencies
Depends on NASM preprocessor glue providing the TASM module; this directory only contributes tests.

## Integration Points
TASM mode is implemented in `nasm-preproc.c`/`nasm-pp.c`, while this make fragment wires test coverage into the build.

## Risks
There is no TASM implementation source file in this directory; build readers must know TASM is a NASM-wrapper mode. Missing the included test fragment would silently drop TASM coverage.

## Test/Build Signals
`make check` should include `tasmpp_test.sh` after this fragment is included.
