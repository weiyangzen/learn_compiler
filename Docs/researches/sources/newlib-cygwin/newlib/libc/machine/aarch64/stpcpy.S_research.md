# Research: sources/newlib-cygwin/newlib/libc/machine/aarch64/stpcpy.S

## Purpose
implements the `stpcpy` libc routine in AArch64 assembly for target-specific performance.

## Important APIs/Data Structures
Public/assembly entries observed: `stpcpy`. The routine is the string copy routine returning the trailing NUL location. Register aliases and local macros in this file define its internal data path.

## Control Flow
This file defines `BUILD_STPCPY` and includes `strcpy.S`, reusing the copy algorithm while changing the result convention to the end pointer.

## Dependencies
Observed includes: `"strcpy.S"`. It depends on the architecture assembler, ABI register conventions, and the parent `Makefile.inc` selecting it for the correct target.

## Integration Points
This file is built into libc through the `AArch64` machine `Makefile.inc` and overrides or complements the generic C implementation for `stpcpy`.

## Risks
Assembly routines are high-risk for unaligned access, page-boundary reads, endian assumptions, register clobbers, CFI/unwind metadata, and edge cases such as zero length, NUL terminators, or overlapping buffers.

## Test/Build Signals
Run architecture builds plus libc string/memory tests for `stpcpy` across zero, small, unaligned, page-boundary, and large inputs; compare against the generic implementation in size-optimized builds where available.
