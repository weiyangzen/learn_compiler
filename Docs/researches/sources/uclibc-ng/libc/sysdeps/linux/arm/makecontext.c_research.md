# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/makecontext.c

## Purpose
Builds a callable ARM `ucontext_t` stack frame by placing arguments, return continuation state, and the target function entry in machine registers/stack slots.

## Important APIs / Data Structures
C entry points or helpers: `func`. Assembly/exported symbols: `__makecontext`. Key macros/constants: `NREG_ARGS`.

## Control Flow
`makecontext rewrites the supplied context: the first ARM register argument slots are filled from the variadic list`, `excess words are copied onto the new stack`, `uc_link` is placed for the start-context continuation, and the PC is redirected to the target function.

## Dependencies
Includes: `stdarg.h`, `ucontext.h`.

## Integration Points
Exports or defines `func`, `__makecontext` for libc internals, public ABI symbols, or linker-visible startup/runtime entry points in the arm port.

## Risks
Context structures are sensitive to stack alignment, PC/LR placement, signal-mask handling, and floating-point state preservation.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `arm` target build. Runtime signal: getcontext/makecontext/swapcontext tests with linked contexts and signal masks should round-trip register and stack state. No source-local test harness is present in the listed file.
