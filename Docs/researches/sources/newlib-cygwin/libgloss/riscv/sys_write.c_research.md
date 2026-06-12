# Research: sources/newlib-cygwin/libgloss/riscv/sys_write.c

## Purpose
Provides the RISC-V normal syscall implementation for `write` in newlib/libgloss.

## Important APIs/Data Structures
Important functions include `_write`. The wrapper uses newlib syscall naming, target syscall constants, and any POSIX structures in the function signature.

## Control Flow
The wrapper forwards arguments to `syscall_errno(SYS_write, ...)` and returns the translated result.

## Dependencies
Depends on `internal_syscall.h` and the syscall number in `machine/syscall.h`.

## Integration Points
Built into RISC-V `libgloss.a` and `libsim.a` as the low-level libc hook for `write`.

## Risks
Argument ordering or width mistakes surface as host syscall failures or data corruption.

## Test/Build Signals
Successful compilation plus a RISC-V simulator/proxy-kernel smoke test for `write` or the libc API above it are the relevant signals.
