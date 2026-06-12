# Research: sources/newlib-cygwin/newlib/libc/machine/aarch64/memrchr.S

## Purpose
implements the `memrchr` libc routine in AArch64 assembly for target-specific performance.

## Important APIs/Data Structures
Public/assembly entries observed: `memrchr`. The routine is the reverse byte-search routine returning the last matching byte in a bounded range. Register aliases and local macros in this file define its internal data path.

## Control Flow
The assembly starts from the end of the bounded range, compares vector chunks against a replicated target byte, masks out bytes outside the range, and returns the highest matching address or NULL.

## Dependencies
Observed includes: `"asmdefs.h"`. It depends on the architecture assembler, ABI register conventions, and the parent `Makefile.inc` selecting it for the correct target.

## Integration Points
This file is built into libc through the `AArch64` machine `Makefile.inc` and overrides or complements the generic C implementation for `memrchr`.

## Risks
Assembly routines are high-risk for unaligned access, page-boundary reads, endian assumptions, register clobbers, CFI/unwind metadata, and edge cases such as zero length, NUL terminators, or overlapping buffers.

## Test/Build Signals
Run architecture builds plus libc string/memory tests for `memrchr` across zero, small, unaligned, page-boundary, and large inputs; compare against the generic implementation in size-optimized builds where available.
