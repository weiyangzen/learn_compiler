# Research: sources/newlib-cygwin/newlib/libc/machine/aarch64/strcpy.S

## Purpose
implements the `STRCPY` libc routine in AArch64 assembly for target-specific performance.

## Important APIs/Data Structures
Public/assembly entries observed: `STRCPY`. The routine is the string copy routine returning the original destination. Register aliases and local macros in this file define its internal data path.

## Control Flow
The assembly copies words/vectors until a NUL byte is detected, writes the final partial block, and returns either the original destination or, under `BUILD_STPCPY`, the end pointer.

## Dependencies
Observed includes: `"asmdefs.h"`. It depends on the architecture assembler, ABI register conventions, and the parent `Makefile.inc` selecting it for the correct target.

## Integration Points
This file is built into libc through the `AArch64` machine `Makefile.inc` and overrides or complements the generic C implementation for `STRCPY`.

## Risks
Assembly routines are high-risk for unaligned access, page-boundary reads, endian assumptions, register clobbers, CFI/unwind metadata, and edge cases such as zero length, NUL terminators, or overlapping buffers.

## Test/Build Signals
Run architecture builds plus libc string/memory tests for `STRCPY` across zero, small, unaligned, page-boundary, and large inputs; compare against the generic implementation in size-optimized builds where available.
