# Research: sources/newlib-cygwin/libgloss/v850/sys/syscall.h

## Purpose

This header defines the V850 numeric syscall identifiers shared by C wrappers and assembly trap code.

## Important APIs/Data Structures

- Defines `SYS_exit`, `SYS_fork`, `SYS_read`, `SYS_write`, `SYS_open`, `SYS_close`, `SYS_wait4`, `SYS_creat`, `SYS_link`, `SYS_unlink`, `SYS_execv`, `SYS_chdir`, `SYS_chmod`, `SYS_chown`, `SYS_lseek`, `SYS_getpid`, `SYS_isatty`, `SYS_fstat`, `SYS_time`, `SYS_stat`, `SYS_pipe`, `SYS_times`, `SYS_execve`, `SYS_gettimeofday`, `SYS_rename`, `SYS_utime`, and `SYS_wait`.
- Guard macro: `_SYS_SYSCALL_H_`.
- Comment notes the file may be included by assembler source.

## Control Flow

The header has no runtime flow. It provides constants that are compiled into wrapper calls and assembly code.

## Dependencies

All V850 syscall wrappers and `trap.S` depend on these stable numeric values matching the simulator/debug monitor ABI.

## Integration Points

This is the central integration contract between V850 libgloss and the monitor.

## Risks

Changing a value breaks binary compatibility with the monitor. Some calls are labeled as not real system calls, so consumers must understand local conventions.

## Test/Build Signals

Build signals are successful inclusion from both C and assembly. Runtime validation comes indirectly from every trap-backed syscall returning sensible monitor results.
