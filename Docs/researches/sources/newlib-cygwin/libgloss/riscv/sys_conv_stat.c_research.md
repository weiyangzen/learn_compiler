# Research: sources/newlib-cygwin/libgloss/riscv/sys_conv_stat.c

## Purpose
Provides the RISC-V normal syscall implementation for `conv_stat` in newlib/libgloss.

## Important APIs/Data Structures
Important functions include `_conv_stat`. The wrapper uses newlib syscall naming, target syscall constants, and any POSIX structures in the function signature.

## Control Flow
The function copies fields from `struct kernel_stat` into newlib `struct stat`, including device, inode, mode, ownership, size, block counts, and timestamps.

## Dependencies
Depends on both structure layouts and the stat-family wrappers that call it.

## Integration Points
Built into RISC-V `libgloss.a` and `libsim.a` as the low-level libc hook for `conv_stat`.

## Risks
Field-size or timestamp layout drift causes silent metadata truncation.

## Test/Build Signals
Successful compilation plus a RISC-V simulator/proxy-kernel smoke test for `conv_stat` or the libc API above it are the relevant signals.
