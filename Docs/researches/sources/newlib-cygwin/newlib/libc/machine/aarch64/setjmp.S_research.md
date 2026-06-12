# Research: sources/newlib-cygwin/newlib/libc/machine/aarch64/setjmp.S

## Purpose
implements the `longjmp` libc routine in AArch64 assembly for target-specific performance.

## Important APIs/Data Structures
Public/assembly entries observed: `longjmp`, `setjmp`. The routine is the `setjmp`/`longjmp` context save and restore routines. Register aliases and local macros in this file define its internal data path.

## Control Flow
The assembly stores callee-saved general registers, floating-point registers, stack pointer, and link register in the jump buffer, while `longjmp` reloads them and normalizes a zero return value to one.

## Dependencies
Observed includes: `"asmdefs.h"`. It depends on the architecture assembler, ABI register conventions, and the parent `Makefile.inc` selecting it for the correct target.

## Integration Points
This file is built into libc through the `AArch64` machine `Makefile.inc` and overrides or complements the generic C implementation for `longjmp`.

## Risks
Assembly routines are high-risk for unaligned access, page-boundary reads, endian assumptions, register clobbers, CFI/unwind metadata, and edge cases such as zero length, NUL terminators, or overlapping buffers.

## Test/Build Signals
Run architecture builds plus libc string/memory tests for `longjmp` across zero, small, unaligned, page-boundary, and large inputs; compare against the generic implementation in size-optimized builds where available.
