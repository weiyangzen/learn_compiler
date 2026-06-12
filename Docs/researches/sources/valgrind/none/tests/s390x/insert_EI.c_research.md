# Research: sources/valgrind/none/tests/s390x/insert_EI.c

## Purpose
`insert_EI.c` tests extended-immediate insert forms `IIHF` and `IILF`.

## Important APIs/Data Structures
The file uses `immsweep` from `insert.h` and encoded opcode macros `IIHF`/`IILF` from `opcodes.h`.

## Control Flow
`main` calls `do_imm_insns`, which sweeps both instructions over zero, byte, halfword, high-halfword, all-ones, and alternating-bit 32-bit immediate patterns.

## Dependencies
It depends on `insert.h`, `opcodes.h`, standard I/O, and s390x extended-immediate instruction support.

## Integration Points
This extends `insert.c` coverage to 32-bit immediate insert forms, using the same macro output format.

## Risks
The immediate values are token-pasted by macros, so they must remain valid hexadecimal fragments without `0x`.

## Test/Build Signals
Successful execution prints deterministic `IIHF`/`IILF` sweep lines. Build requires the encoded macros from `opcodes.h`.
