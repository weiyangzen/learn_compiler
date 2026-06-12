# Research: sources/uclibc-ng/libc/sysdeps/linux/avr32/setjmp.S

## Purpose
Implements avr32 setjmp-family entry points that save nonvolatile machine state and optionally signal-mask state into the architecture `jmp_buf` layout.

## Important APIs / Data Structures
Assembly/exported symbols: `__sigsetjmp`.

## Control Flow
The setjmp path stores callee-saved registers and stack/program-counter state in fixed `jmp_buf` slots, then either tail-calls signal-mask save logic or returns zero for the initial call.

## Dependencies
Dependencies are mostly implicit assembler, linker, compiler, and uClibc ABI conventions rather than C includes in this file.

## Integration Points
Exports or defines `__sigsetjmp` for libc internals, public ABI symbols, or linker-visible startup/runtime entry points in the avr32 port.

## Risks
The saved-register layout must stay synchronized with `bits/setjmp.h`, unwind helpers, and assembly offsets, or nonlocal jumps and cancellation can resume on invalid stacks.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `avr32` target build. Runtime signal: setjmp/longjmp and pthread cancellation smoke tests should preserve callee-saved registers and stack unwinding decisions. No source-local test harness is present in the listed file.
