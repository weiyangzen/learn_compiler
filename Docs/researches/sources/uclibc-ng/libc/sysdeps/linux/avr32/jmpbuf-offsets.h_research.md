# Research: sources/uclibc-ng/libc/sysdeps/linux/avr32/jmpbuf-offsets.h

## Purpose
Defines the saved stack-pointer slot used by avr32 unwinding helpers to interpret `jmp_buf` without depending on C layout details.

## Important APIs / Data Structures
Key macros/constants: `__JMP_BUF_SP`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Dependencies are mostly implicit assembler, linker, compiler, and uClibc ABI conventions rather than C includes in this file.

## Integration Points
Integrated as an architecture-specific support file in the avr32 sysdeps directory; consumers rely on its macros or object code through libc build selection.

## Risks
The saved-register layout must stay synchronized with `bits/setjmp.h`, unwind helpers, and assembly offsets, or nonlocal jumps and cancellation can resume on invalid stacks.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `avr32` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. No source-local test harness is present in the listed file.
