# Research: sources/newlib-cygwin/newlib/libc/machine/aarch64/strchr.S

## Purpose
implements the `strchr` libc routine in AArch64 assembly for target-specific performance.

## Important APIs/Data Structures
Public/assembly entries observed: `strchr`. The routine is the string character search routine returning the first match before or at NUL. Register aliases and local macros in this file define its internal data path.

## Control Flow
The assembly scans NUL-terminated data in vector chunks, detects both target-character and NUL bytes, and returns the target address only if it appears before the terminator.

## Dependencies
Observed includes: `"asmdefs.h"`. It depends on the architecture assembler, ABI register conventions, and the parent `Makefile.inc` selecting it for the correct target.

## Integration Points
This file is built into libc through the `AArch64` machine `Makefile.inc` and overrides or complements the generic C implementation for `strchr`.

## Risks
Assembly routines are high-risk for unaligned access, page-boundary reads, endian assumptions, register clobbers, CFI/unwind metadata, and edge cases such as zero length, NUL terminators, or overlapping buffers.

## Test/Build Signals
Run architecture builds plus libc string/memory tests for `strchr` across zero, small, unaligned, page-boundary, and large inputs; compare against the generic implementation in size-optimized builds where available.
