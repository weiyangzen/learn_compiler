# Research: sources/newlib-cygwin/newlib/libc/machine/hppa/memchr.S

## Purpose
Implements HPPA `memchr` as a byte scan.

## Important APIs/Data Structures
Exports `memchr` through `ENTRY/EXIT`. Arguments use HPPA aliases: `arg0` source, `arg1` character, `arg2` count; return value is `ret0`.

## Control Flow
If count is nonpositive, returns NULL. It masks the character to an unsigned byte, loads bytes with post-increment, compares to the target, decrements count, and returns either the matching address or NULL.

## Dependencies
Depends on `DEFS.h`/`pcc_prefix.s` register aliases and HPPA byte-load/branch delay-slot behavior.

## Integration Points
Built by HPPA `Makefile.inc` as the libc `memchr` implementation.

## Risks
Risks include count signedness around zero/nonpositive values, delay-slot correctness, and masking `c` to byte before comparison.

## Test/Build Signals
Tests should cover zero length, missing character, first/last byte match, high-bit character values, and returned pointer accuracy.
