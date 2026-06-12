# Research: sources/newlib-cygwin/libgloss/sparc/libsys/sbrk.S

## Purpose
This file implements SPARC libsys `sbrk`/`brk` wrappers, with optional reentrant names, around the host `brk` syscall.

## Important APIs/Data Structures
It exports `sbrk` and `brk`, or `_sbrk_r` and `_brk_r` when `REENT` is defined. It uses private `curbrk`, `SYS_brk`, and `cerror`/`cerror_r`.

## Control Flow
`sbrk` aligns the increment and current break to 8 bytes, computes the requested new break, traps to `SYS_brk`, updates `curbrk` on success, and returns the previous break. `brk` aligns the requested address, traps, updates `curbrk`, and returns zero. Both branch to the appropriate error handler on carry-set.

## Dependencies
It includes `syscallasm.h` and depends on `cerror.S` defining `curbrk` and error handlers. It also has `__sparc_v9__` load-width handling for reading `curbrk`.

## Integration Points
Newlib allocation uses this as the heap-growth backend for libsys programs, while reentrant variants satisfy `REENTRANT_SYSCALLS_PROVIDED` builds.

## Risks
`curbrk` storage width and pointer-size assumptions are delicate. The implementation trusts the OS `brk` semantics and does not independently check heap limits.

## Test/Build Signals
Build signals are assembly in normal and `REENT` modes. Runtime tests should allocate via `malloc`, call `sbrk(0)`, and force a failing `brk` to validate errno behavior.
