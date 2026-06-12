# Research: sources/uclibc-ng/libc/unistd/swab.c

## Purpose

Implements `swab`, copying bytes from source to destination while swapping each adjacent byte pair.

## Important APIs/Data Structures

Uses `ssize_t`, `unsigned short` iteration, and `bswap_16` from `<byteswap.h>` for the actual byte swap.

## Control Flow

The function treats `count >> 1` pairs as 16-bit units, reads each pair into a temporary to avoid macro side effects, byte-swaps it, and writes to destination; odd trailing bytes are ignored.

## Dependencies

Depends on `<unistd.h>`, `<sys/types.h>`, and `<byteswap.h>`.

## Integration Points

Integrated with legacy byte-order conversion APIs used by applications processing binary data.

## Risks

Alignment and overlap assumptions are the main concerns; the implementation operates on `unsigned short *` rather than byte pointers.

## Test/Build Signals

Signals are tests for even/odd byte counts, basic swapped output, and behavior on architectures sensitive to unaligned halfword access.
