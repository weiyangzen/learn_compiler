# Research: sources/uclibc-ng/libc/sysdeps/linux/c6x/sigaction.c

## Purpose
Implements the c6x `sigaction` libc wrapper, translating libc signal action structures to the kernel ABI and installing restorer trampolines when required.

## Important APIs / Data Structures
C entry points or helpers: `__libc_sigaction. Assembly/exported symbols: sigaction`, `__libc_sigaction. Data structures: kernel_sigaction. Key macros/constants: SA_RESTORER`, `RESTORE`, `RESTORE2. Kernel syscall references: rt_sigaction`, `rt_sigreturn`, `sigreturn`.

## Control Flow
`__libc_sigaction` copies user handlers and masks into a kernel action, chooses a restorer symbol when `SA_RESTORER` is needed, invokes `rt_sigaction`, then translates the old action back for the caller.

## Dependencies
Includes: `errno.h`, `signal.h`, `string.h`, `sys/syscall.h`, `bits/kernel_sigaction.h`, `pthreadP.h. Depends on Linux syscall numbers/semantics for rt_sigaction`, `rt_sigreturn`, `sigreturn`.

## Integration Points
Exports or defines `__libc_sigaction`, `sigaction` for libc internals, public ABI symbols, or linker-visible startup/runtime entry points in the c6x port.

## Risks
Signal restorer and mask layout must match kernel expectations exactly; mismatches usually fail only under signal delivery or threaded cancellation.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `c6x target build. Runtime signal: signal-handler tests should cover old-action return`, `SA_SIGINFO`, restorer selection, and return from handler. No source-local test harness is present in the listed file.
