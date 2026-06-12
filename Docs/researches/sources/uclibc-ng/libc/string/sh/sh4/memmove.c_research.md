# Research: sources/uclibc-ng/libc/string/sh/sh4/memmove.c

## Purpose
Provides the SH4 C `memmove` implementation, choosing copy direction to preserve overlapping ranges and using word-sized fast paths where alignment permits.

## Important APIs/Data Structures
The exported API is `void *memmove(void *dest, const void *src, size_t n)`. It uses byte pointers, unsigned-long transfers, and returns the original destination.

## Control Flow
The function compares source and destination addresses to choose forward or backward copying. Within each direction it uses byte loops for alignment and tails and word loops for the bulk transfer.

## Dependencies
Depends on local libc string declarations and SH4 compiler behavior for efficient word copies. It can call or coexist with the SH4 assembly `memcpy` implementation in the same directory.

## Integration Points
This file supplies SH4 `memmove when the architecture string directory is selected`, `complementing SH4 assembly implementations of memcpy`, `memset`, `strcpy`, `and strncpy`.

## Risks
Overlap direction is the key correctness risk. Word accesses must only be used when alignment and length make them safe, and compiler optimizations must not transform the operation into unsafe memcpy semantics.

## Test/Build Signals
Run memmove tests for identical pointers, zero length, forward overlap, backward overlap, every alignment offset, and short lengths around word-size boundaries.
