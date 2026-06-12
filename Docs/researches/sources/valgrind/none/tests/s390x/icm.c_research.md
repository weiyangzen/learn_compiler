# Research: sources/valgrind/none/tests/s390x/icm.c

## Purpose
`icm.c` tests Insert Characters under Mask (`ICM`) and high-word `ICMH` over all mask values and many byte patterns.

## Important APIs/Data Structures
Macros `icm` and `icmh` load a 64-bit slot, execute the instruction with a selected mask and source bytes, and store the slot back. The local `test` macro applies masks 0 through 15 and uses `get_cc` from `test.h`.

## Control Flow
`main` initializes a long array and byte buffers, then repeatedly applies the `test` macro at different offsets and source byte patterns. Finally it dumps the modified array bytes with `dump_field`.

## Dependencies
It depends on `test.h` for condition-code capture and dump helpers, standard I/O, and s390x inline assembly.

## Integration Points
The test validates both data insertion and condition-code side effects for ICM-family instructions in the none-tool suite.

## Risks
The macro indexes into `a` using prior condition codes, so one wrong condition code can alter later storage locations and create cascading output differences.

## Test/Build Signals
Successful execution emits a deterministic field dump. Build requires `test.h` and assembler support for `icm`/`icmh`.
