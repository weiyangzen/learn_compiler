# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/setcontext.S

## Purpose
Implements the ARM `setcontext` context API entry point in assembly, saving or restoring register state according to `ucontext_t` offsets.

## Important APIs / Data Structures
Assembly/exported symbols: `__setcontext`, `__startcontext`.

## Control Flow
The assembly follows the ucontext offset table: save routines copy preserved registers, SP/LR/PC, signal mask, and selected floating-point state; restore routines reload that state and branch back through the restored PC or continuation label.

## Dependencies
Includes: `sysdep.h`, `ucontext_i.h`.

## Integration Points
Exports or defines `__setcontext`, `__startcontext` for libc internals, public ABI symbols, or linker-visible startup/runtime entry points in the arm port.

## Risks
Context structures are sensitive to stack alignment, PC/LR placement, signal-mask handling, and floating-point state preservation.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `arm` target build. Runtime signal: getcontext/makecontext/swapcontext tests with linked contexts and signal masks should round-trip register and stack state. No source-local test harness is present in the listed file.
