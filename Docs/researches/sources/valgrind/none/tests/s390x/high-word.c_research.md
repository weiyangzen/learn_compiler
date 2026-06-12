# Research: sources/valgrind/none/tests/s390x/high-word.c

## Purpose
`high-word.c` tests high-word facility instructions, including `BRCTH` and rotate/insert selected bits high/low forms.

## Important APIs/Data Structures
`check_brcth` drives nested loop behavior using a manually encoded `BRCTH`. `DO_RISBXG` emits encoded `RISBLG`/`RISBHG` operations over fixed 64-bit test values.

## Control Flow
`main` runs `check_brcth` with three count combinations, printing inner and outer iteration markers, then calls `check_risbxg` to execute full, middle, and wraparound bit-copy cases.

## Dependencies
It includes `opcodes.h` for encoded high-word macros and uses standard I/O/integer types. Inline assembly clobbers many GPRs/FPRs around `brasl`.

## Integration Points
This is a direct regression test for VEX support of the high-word facility and its interaction with branch/count control flow.

## Risks
Output depends on exact loop counts and instruction layout. The broad clobber list is required because helper calls occur inside assembly-driven loops.

## Test/Build Signals
Successful execution prints predictable `+` and `.` iteration patterns and resulting bit-operation lines. Build requires high-word instruction encodings through `opcodes.h`.
