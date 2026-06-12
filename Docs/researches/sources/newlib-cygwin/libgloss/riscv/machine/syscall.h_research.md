# Research: sources/newlib-cygwin/libgloss/riscv/machine/syscall.h

## Purpose
Central RISC-V syscall-number header for both normal `ecall` wrappers and semihosting calls.

## Important APIs/Data Structures
Defines syscall constants such as `_MACHINE_SYSCALL_H`, `SYS_dup`, `SYS_fcntl`, `SYS_faccessat`, `SYS_chdir`, `SYS_openat`, `SYS_close`, `SYS_getdents`, `SYS_lseek`, `SYS_read`, `SYS_write`, `SYS_writev`, `SYS_pread`, `SYS_pwrite` and semihosting operation ids such as `SEMIHOST_clock`, `SEMIHOST_close`, `SEMIHOST_elapsed`, `SEMIHOST_errno`, `SEMIHOST_exit`, `SEMIHOST_exit_extended`, `SEMIHOST_flen`, `SEMIHOST_get_cmdline`, `SEMIHOST_heapinfo`, `SEMIHOST_iserror`, `SEMIHOST_istty`, `SEMIHOST_open`.

## Control Flow
The header has no runtime flow; wrappers include it to select the numeric operation passed to `ecall` or semihosting `ebreak`.

## Dependencies
Depends on the RISC-V Linux/proxy-kernel syscall ABI and the semihosting ABI remaining numerically compatible with these definitions.

## Integration Points
Installed under the target machine include directory and included by RISC-V libgloss C/assembly sources.

## Risks
Wrong constants route wrappers to the wrong host service, which can cause silent data corruption as well as simple failures.

## Test/Build Signals
Successful compilation plus syscall smoke tests for file I/O, time, exit, and semihosting validate the constants.
