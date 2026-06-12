# Research: sources/uclibc-ng/libc/string/sh/memchr.S

## Purpose
SuperH byte-loop `memchr` implementation.

## Important APIs/Data Structures
Exports `memchr with ENTRY/END and libc_hidden_def; uses r4 buffer`, `r5 character`, `r6 length`, `and r0` return.

## Control Flow
The loop exits when length is zero, loads one byte at a time, compares against the target byte, and returns either the matching address or zero.

## Dependencies
Depends on `<sysdep.h>` and SuperH assembler conventions.

## Integration Points
Provides the generic SuperH `memchr` architecture override.

## Risks
It is simple but length accounting and signed/unsigned byte comparison must remain correct for high-bit byte values.

## Test/Build Signals
Assemble for SH and test zero length, first/last/missing match, and high-bit target bytes.
