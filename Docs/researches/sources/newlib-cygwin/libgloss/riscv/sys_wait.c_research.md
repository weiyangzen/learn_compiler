# Research: sources/newlib-cygwin/libgloss/riscv/sys_wait.c

## Purpose
Provides the RISC-V normal syscall implementation for `wait` in newlib/libgloss.

## Important APIs/Data Structures
Important functions include `_wait`. The wrapper uses newlib syscall naming, target syscall constants, and any POSIX structures in the function signature.

## Control Flow
The function implements a minimal process-less or unsupported-operation stub: it sets `errno = ECHILD` and returns -1 because there are no child processes.

## Dependencies
Depends mostly on newlib syscall naming and errno constants rather than a host syscall.

## Integration Points
Built into RISC-V `libgloss.a` and `libsim.a` as the low-level libc hook for `wait`.

## Risks
Applications expecting hosted POSIX behavior will receive the documented stub response.

## Test/Build Signals
Successful compilation plus a RISC-V simulator/proxy-kernel smoke test for `wait` or the libc API above it are the relevant signals.
