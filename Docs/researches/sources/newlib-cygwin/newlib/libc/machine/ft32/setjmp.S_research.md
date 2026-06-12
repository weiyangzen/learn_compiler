# Research: sources/newlib-cygwin/newlib/libc/machine/ft32/setjmp.S

## Purpose
Implements FT32 `setjmp` and `longjmp` by saving all relevant registers into a 108-byte buffer.

## Important APIs/Data Structures
Exports `setjmp` and `longjmp`. The buffer stores return address in `$r5` and registers `$r6-$r31` at 4-byte offsets, for 27 words total.

## Control Flow
`setjmp` pops the return address, stores it and registers into the buffer, returns zero by jumping to `$r5`. `longjmp` converts zero values to one, reloads the saved registers, moves the return value into `$r0`, and jumps to the saved `$r5`.

## Dependencies
Depends on FT32 load/store immediate syntax, calling convention, and stack/return-address handling through `pop.l` and `jmpi`.

## Integration Points
Built by FT32 `Makefile.inc` as nonlocal jump support for libc.

## Risks
Popping the return address rather than reading it non-destructively is ABI-sensitive. Buffer size/order must match `<setjmp.h>`, and restoring `$r0` near the end must not destroy the buffer pointer too early.

## Test/Build Signals
Assemble for FT32 and test nonlocal jumps, zero conversion, saved register preservation, and stack behavior across nested calls.
