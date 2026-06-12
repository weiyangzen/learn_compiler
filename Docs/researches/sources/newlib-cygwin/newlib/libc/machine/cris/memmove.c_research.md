# Research: sources/newlib-cygwin/newlib/libc/machine/cris/memmove.c

## Purpose
Provides CRIS-specific `memmove`, including correct behavior for overlapping source and destination ranges.

## Important APIs/Data Structures
Exports `memmove(void *, const void *, size_t)`. Important internal state is source/destination pointer ordering, length counters, and byte/word copy loops.

## Control Flow
The routine chooses forward copy when destination is before source or non-overlapping, and backward copy when copying forward would overwrite unread source bytes. Wider aligned moves are used where safe, with byte cleanup around them.

## Dependencies
Depends on CRIS compiler and target memory semantics plus standard size/pointer types. It integrates with `memcpy`-style helpers only if the source file explicitly does so.

## Integration Points
Built by the CRIS machine make fragment and supplies the libc `memmove` symbol used by generic code and applications.

## Risks
The highest risk is overlap-boundary logic, especially exact equality, zero length, and ranges that partially overlap by one byte. Alignment optimizations must not read/write outside the requested range.

## Test/Build Signals
Runtime tests should include every overlap ordering, zero length, small lengths, unaligned addresses, and comparison to a byte-accurate reference implementation.
