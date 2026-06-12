# Research: sources/uclibc-ng/libc/sysdeps/linux/avr32/sigrestorer.S

## Purpose
Provides avr32 signal-restorer trampoline code that returns from kernel-delivered signal handlers through the appropriate sigreturn syscall.

## Important APIs / Data Structures
Kernel syscall references: `rt_sigreturn`.

## Control Flow
Signal handlers return into the exported restorer label; that label loads the sigreturn syscall number and traps into the kernel without returning through normal C call frames.

## Dependencies
Includes: `sys/syscall.h`. Depends on Linux syscall numbers/semantics for `rt_sigreturn`.

## Integration Points
Integrated as an architecture-specific support file in the avr32 sysdeps directory; consumers rely on its macros or object code through libc build selection.

## Risks
Signal restorer and mask layout must match kernel expectations exactly; mismatches usually fail only under signal delivery or threaded cancellation.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `avr32 target build. Runtime signal: signal-handler tests should cover old-action return`, `SA_SIGINFO`, restorer selection, and return from handler. No source-local test harness is present in the listed file.
