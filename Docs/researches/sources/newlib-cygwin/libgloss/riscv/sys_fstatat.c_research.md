# Research: sources/newlib-cygwin/libgloss/riscv/sys_fstatat.c

## Purpose
Provides the RISC-V normal syscall implementation for `fstatat` in newlib/libgloss.

## Important APIs/Data Structures
Important functions include `_fstatat`. The wrapper uses newlib syscall naming, target syscall constants, and any POSIX structures in the function signature.

## Control Flow
The wrapper invokes `SYS_fstatat` into a local `struct kernel_stat`, then calls `_conv_stat` on success before returning.

## Dependencies
Depends on `internal_syscall.h`, `kernel_stat.h`, and the kernel/proxy stat layout.

## Integration Points
Built into RISC-V `libgloss.a` and `libsim.a` as the low-level libc hook for `fstatat`.

## Risks
A kernel/newlib stat layout mismatch or failed conversion corrupts metadata returned to libc callers.

## Test/Build Signals
Successful compilation plus a RISC-V simulator/proxy-kernel smoke test for `fstatat` or the libc API above it are the relevant signals.
