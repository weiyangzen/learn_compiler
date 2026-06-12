# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/getcontext.S

## Purpose

Captures the current Xtensa machine context into a `ucontext_t` object.

## Important APIs/Data Structures

Exports `__getcontext` and weak-aliases `getcontext`. It writes program counter, stack pointer, register array fields, and signal mask/context metadata according to `ucontext_i.h` offsets.

## Control Flow

The function stores the caller-visible register state into `ucp->uc_mcontext`, returns zero for the initial capture, and leaves enough state for `setcontext` or `swapcontext` to resume later.

## Dependencies

Depends on `sysdep.h`, generated `ucontext_i.h` offsets, Xtensa ABI register layout, and signal-mask conventions.

## Integration Points

Integrated with `setcontext.S`, `swapcontext.S`, and `makecontext.c` under `UCLIBC_HAS_CONTEXT_FUNCS`.

## Risks

Offset drift between `sys/ucontext.h`, generated offset headers, and assembly stores can silently corrupt contexts.

## Test/Build Signals

Signals are assembly success and runtime context tests where `getcontext` returns once on capture and again after restoration with expected registers.
