# Research: sources/newlib-cygwin/libgloss/riscv/kernel_stat.h

## Purpose
Declares the RISC-V kernel-facing `struct kernel_stat` layout and conversion hook for newlib `struct stat`.

## Important APIs/Data Structures
Defines `struct kernel_stat` with device, inode, mode, uid/gid, size, block, and `timespec` fields, plus `_conv_stat(struct stat *, struct kernel_stat *)`.

## Control Flow
No runtime flow is defined here; syscall wrappers fill `kernel_stat` and call `_conv_stat` implemented in `sys_conv_stat.c`.

## Dependencies
Depends on `<time.h>` and `<sys/stat.h>` layouts matching the target ABI.

## Integration Points
Included by RISC-V stat-family wrappers such as `_stat`, `_fstat`, `_lstat`, and `_fstatat`.

## Risks
Layout drift from the kernel/proxy ABI will corrupt file metadata conversion.

## Test/Build Signals
Stat-family tests comparing size/mode/timestamps through newlib are the useful signals.
