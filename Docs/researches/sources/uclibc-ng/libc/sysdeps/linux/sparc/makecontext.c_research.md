# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc/makecontext.c

## Purpose
Implements part of the POSIX ucontext support for SPARC32, saving/restoring register state, signal masks, and synthetic call frames for user-level context switches.

## Important APIs/Data Structures
Symbols: `__makecontext -> makecontext`, `__makecontext. Data structures/types include return`.

## Control Flow
The function computes an aligned stack frame at the top of `uc_stack`, seeds outgoing argument registers and stack argument slots, links `uc_link`, and sets PC/NPC plus return address so returning from `func` enters `__start_context`.

## Dependencies
Includes `sysdep.h`, `stdarg.h`, `stdint.h`, `ucontext.h. Depends on local sysdep.h` assembler macros and hidden-symbol conventions.

## Integration Points
Integrates with `<ucontext.h>`, `ucontext_i.h`, signal-mask syscalls, and setjmp/longjmp-style continuation semantics for user-level scheduling and coroutine users.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Context code intentionally omits some asynchronous/FPU state; using it outside synchronous switching assumptions can lose state.

## Test/Build Signals
Compile the C object with SPARC target headers and run ABI-level libc tests where available. Run setjmp/longjmp and getcontext/makecontext/swapcontext tests that validate stack switching, linked contexts, and signal-mask preservation.
