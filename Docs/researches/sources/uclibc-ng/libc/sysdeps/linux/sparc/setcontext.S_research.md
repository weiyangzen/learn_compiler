# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc/setcontext.S

## Purpose
Implements part of the POSIX ucontext support for SPARC32, saving/restoring register state, signal masks, and synthetic call frames for user-level context switches.

## Important APIs/Data Structures
Symbols: `__setcontext`, `__start_context`, `__setcontext -> setcontext. Key macros/constants: ST_FLUSH_WINDOWS=3`.

## Control Flow
The routine copies general registers and stack/window state to or from `ucontext_i.h` offsets, uses `rt_sigprocmask` to save or install signal masks, flushes register windows where needed, and returns as though the saved context resumed normally.

## Dependencies
Includes `sysdep.h`, `ucontext_i.h. Uses Linux syscall numbers __NR_rt_sigprocmask. Depends on generated/private ucontext_i.h offsets matching ucontext_t layout. Depends on local sysdep.h` assembler macros and hidden-symbol conventions.

## Integration Points
Integrates with `<ucontext.h>`, `ucontext_i.h`, signal-mask syscalls, and setjmp/longjmp-style continuation semantics for user-level scheduling and coroutine users.

## Risks
Register offsets, stack bias, and frame sizes are ABI-sensitive; small changes can silently break unwinding, signal return, or context switching. Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Context code intentionally omits some asynchronous/FPU state; using it outside synchronous switching assumptions can lose state.

## Test/Build Signals
Assemble/link the SPARC target objects with the configured cross toolchain. Run setjmp/longjmp and getcontext/makecontext/swapcontext tests that validate stack switching, linked contexts, and signal-mask preservation.
