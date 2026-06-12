# Research: sources/newlib-cygwin/newlib/libc/machine/aarch64/memchr.S

## Purpose
implements the `memchr` libc routine in AArch64 assembly for target-specific performance.

## Important APIs/Data Structures
Public/assembly entries observed: `memchr`. The routine is the byte-search routine returning the first matching byte within a bounded memory range. Register aliases and local macros in this file define its internal data path.

## Control Flow
The assembly broadcasts the target byte into SIMD lanes, handles alignment and small counts, scans vector blocks for equality, derives a syndrome mask, and returns either the matching address or NULL.

## Dependencies
Observed includes: `"asmdefs.h"`. It depends on the architecture assembler, ABI register conventions, and the parent `Makefile.inc` selecting it for the correct target.

## Integration Points
This file is built into libc through the `AArch64` machine `Makefile.inc` and overrides or complements the generic C implementation for `memchr`.

## Risks
Assembly routines are high-risk for unaligned access, page-boundary reads, endian assumptions, register clobbers, CFI/unwind metadata, and edge cases such as zero length, NUL terminators, or overlapping buffers.

## Test/Build Signals
Run architecture builds plus libc string/memory tests for `memchr` across zero, small, unaligned, page-boundary, and large inputs; compare against the generic implementation in size-optimized builds where available.
