# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/sigaction.c

## Purpose
Implements the arm `sigaction` libc wrapper, translating libc signal action structures to the kernel ABI and installing restorer trampolines when required.

## Important APIs / Data Structures
C entry points or helpers: `__libc_sigaction. Assembly/exported symbols: sigaction`, `__libc_sigaction. Data structures: sigaction`, `old_kernel_sigaction. Key macros/constants: SA_RESTORER`, `choose_restorer. Kernel syscall references: rt_sigreturn`, `rt_sigaction`.

## Control Flow
`__libc_sigaction` copies user handlers and masks into a kernel action, chooses a restorer symbol when `SA_RESTORER` is needed, invokes `rt_sigaction`, then translates the old action back for the caller.

## Dependencies
Includes: `errno.h`, `signal.h`, `string.h`, `sys/syscall.h`, `bits/kernel_sigaction.h. Depends on Linux syscall numbers/semantics for rt_sigreturn`, `rt_sigaction`.

## Integration Points
Exports or defines `__libc_sigaction`, `sigaction` for libc internals, public ABI symbols, or linker-visible startup/runtime entry points in the arm port.

## Risks
Signal restorer and mask layout must match kernel expectations exactly; mismatches usually fail only under signal delivery or threaded cancellation.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `arm target build. Runtime signal: signal-handler tests should cover old-action return`, `SA_SIGINFO`, restorer selection, and return from handler. No source-local test harness is present in the listed file.
