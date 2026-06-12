# Research: sources/valgrind/none/tests/s390x/or_EI.c

## Purpose
`or_EI.c` tests extended-immediate OR forms `OIHF` and `OILF`.

## Important APIs/Data Structures
It uses `immsweep` from `or.h` and encoded instruction macros from `opcodes.h`.

## Control Flow
`main` calls `do_imm_insns`, which sweeps `OIHF` and `OILF` over 32-bit immediate patterns including zero, byte/halfword patterns, high-halfword patterns, all ones, and alternating bits.

## Dependencies
It includes `or.h`, `opcodes.h`, standard I/O, and s390x extended-immediate support.

## Integration Points
This complements `or.c` by covering 32-bit immediate OR instruction encodings.

## Risks
Immediate values are macro tokens, not runtime values, so formatting must remain exactly compatible with `or.h` token pasting.

## Test/Build Signals
Successful execution prints deterministic `OIHF`/`OILF` result lines.
