# Research: sources/uclibc-ng/libc/sysdeps/linux/avr32/__longjmp.S

## Purpose
Implements avr32 `__longjmp`, restoring saved machine registers from `jmp_buf` and resuming execution with the requested return value.

## Important APIs / Data Structures
Assembly/exported symbols: `__longjmp`.

## Control Flow
The longjmp path loads saved registers and stack/program-counter state from `jmp_buf`, normalizes a zero requested value to one where required, and branches to the saved continuation point.

## Dependencies
Dependencies are mostly implicit assembler, linker, compiler, and uClibc ABI conventions rather than C includes in this file.

## Integration Points
Exports or defines `__longjmp` for libc internals, public ABI symbols, or linker-visible startup/runtime entry points in the avr32 port.

## Risks
The saved-register layout must stay synchronized with `bits/setjmp.h`, unwind helpers, and assembly offsets, or nonlocal jumps and cancellation can resume on invalid stacks.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `avr32` target build. Runtime signal: setjmp/longjmp and pthread cancellation smoke tests should preserve callee-saved registers and stack unwinding decisions. No source-local test harness is present in the listed file.
