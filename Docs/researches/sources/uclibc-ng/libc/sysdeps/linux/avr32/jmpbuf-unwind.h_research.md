# Research: sources/uclibc-ng/libc/sysdeps/linux/avr32/jmpbuf-unwind.h

## Purpose
Defines avr32 predicates used by pthread cancellation/unwind code to determine whether a `jmp_buf` frame unwinds past a target frame address.

## Important APIs / Data Structures
Key macros/constants: `_JMPBUF_UNWINDS`.

## Control Flow
The macros compare the saved stack pointer or adjusted CFA from `jmp_buf` against the active frame address, relying on the architecture stack-growth direction encoded in the port.

## Dependencies
Includes: `setjmp.h`, `jmpbuf-offsets.h`.

## Integration Points
Integrated as an architecture-specific support file in the avr32 sysdeps directory; consumers rely on its macros or object code through libc build selection.

## Risks
The saved-register layout must stay synchronized with `bits/setjmp.h`, unwind helpers, and assembly offsets, or nonlocal jumps and cancellation can resume on invalid stacks.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `avr32` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. No source-local test harness is present in the listed file.
