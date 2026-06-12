# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/__start_context.S

## Purpose
Implements part of the POSIX ucontext support for SPARC64, saving/restoring register state, signal masks, and synthetic call frames for user-level context switches.

## Important APIs/Data Structures
Symbols: `__start_context`.

## Control Flow
When a makecontext function returns, this helper fetches the linked context, calls `__setcontext` if one exists, and falls back to `_exit`/`exit` if context restoration cannot continue.

## Dependencies
Includes `sysdep.h`. Depends on local `sysdep.h` assembler macros and hidden-symbol conventions.

## Integration Points
Integrates with `<ucontext.h>`, `ucontext_i.h`, signal-mask syscalls, and setjmp/longjmp-style continuation semantics for user-level scheduling and coroutine users.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Context code intentionally omits some asynchronous/FPU state; using it outside synchronous switching assumptions can lose state.

## Test/Build Signals
Assemble/link the SPARC target objects with the configured cross toolchain. Run setjmp/longjmp and getcontext/makecontext/swapcontext tests that validate stack switching, linked contexts, and signal-mask preservation.
