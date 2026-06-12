# Research: sources/newlib-cygwin/newlib/libc/machine/arc/memcpy.S

## Purpose
implements the `memcpy` libc routine in ARC assembly for target-specific performance.

## Important APIs/Data Structures
Public/assembly entries observed: `memcpy`. The routine is the non-overlap memory copy routine returning the destination pointer. Register aliases and local macros in this file define its internal data path.

## Control Flow
The assembly shares an entry alias with `memmove`, separates small/medium/large copies, copies forward or backward as needed, and preserves the destination pointer as the return value.

## Dependencies
Observed includes: `"asm.h"`. It depends on the architecture assembler, ABI register conventions, and the parent `Makefile.inc` selecting it for the correct target.

## Integration Points
This file is built into libc through the `ARC` machine `Makefile.inc` and overrides or complements the generic C implementation for `memcpy`.

## Risks
Assembly routines are high-risk for unaligned access, page-boundary reads, endian assumptions, register clobbers, CFI/unwind metadata, and edge cases such as zero length, NUL terminators, or overlapping buffers.

## Test/Build Signals
Run architecture builds plus libc string/memory tests for `memcpy` across zero, small, unaligned, page-boundary, and large inputs; compare against the generic implementation in size-optimized builds where available.
