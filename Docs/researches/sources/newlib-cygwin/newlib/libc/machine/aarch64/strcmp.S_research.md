# Research: sources/newlib-cygwin/newlib/libc/machine/aarch64/strcmp.S

## Purpose
implements the `strcmp` libc routine in AArch64 assembly for target-specific performance.

## Important APIs/Data Structures
Public/assembly entries observed: `strcmp`. The routine is the NUL-terminated string comparison routine. Register aliases and local macros in this file define its internal data path.

## Control Flow
The assembly compares aligned or unaligned words, combines NUL detection with difference detection, and computes the return value from the first significant byte.

## Dependencies
Observed includes: `"asmdefs.h"`. It depends on the architecture assembler, ABI register conventions, and the parent `Makefile.inc` selecting it for the correct target.

## Integration Points
This file is built into libc through the `AArch64` machine `Makefile.inc` and overrides or complements the generic C implementation for `strcmp`.

## Risks
Assembly routines are high-risk for unaligned access, page-boundary reads, endian assumptions, register clobbers, CFI/unwind metadata, and edge cases such as zero length, NUL terminators, or overlapping buffers.

## Test/Build Signals
Run architecture builds plus libc string/memory tests for `strcmp` across zero, small, unaligned, page-boundary, and large inputs; compare against the generic implementation in size-optimized builds where available.
