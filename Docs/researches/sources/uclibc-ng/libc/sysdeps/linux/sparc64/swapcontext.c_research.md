# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/swapcontext.c

## Purpose

`swapcontext.c` implements SPARC64 `__swapcontext`, saving the current user context and transferring to another context through the local context routines.

## Important APIs and Data Structures

Visible declarations include macros none detected, types or tagged layouts none detected, functions `__swapcontext`, and assembly/public labels `__swapcontext`. Direct include inputs are `ucontext.h`.

## Control Flow

The function validates and saves the outgoing context, including signal-mask state, then calls the architecture context restore path for the incoming `ucontext_t`. Error returns are propagated using the normal libc convention.

## Dependencies

The C implementation depends on local includes `ucontext.h`, the SPARC64 syscall ABI, libc errno and alias/visibility helpers, and any public structures whose offsets are consumed by assembly or the kernel.

## Integration Points

It binds the public `swapcontext` API to SPARC64 `getcontext`/`setcontext` machinery and the `sys/ucontext.h` register layout used by signal and user-context code.

## Risks

Context switching is sensitive to saved stack pointer, register window state, signal masks, and alias visibility. A mismatch between C structure offsets and assembly helpers can corrupt resumed execution.

## Test and Build Signals

Useful signals are target compilation, symbol/alias inspection, and a small runtime exercise that covers success and error returns. For context routines, include stack switching and signal-mask checks; for syscall error paths, verify errno and return values.
