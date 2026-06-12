# Research: sources/newlib-cygwin/libgloss/syscall.h

## Purpose
Generic libgloss syscall-number header shared by low-level syscall shims and simulator/monitor interfaces.

## Important APIs/Data Structures
- Macros/constants include `LIBGLOSS_SYSCALL_H`, `SYS_exit`, `SYS_open`, `SYS_close`, `SYS_read`, `SYS_write`, `SYS_lseek`, `SYS_unlink`, `SYS_getpid`, `SYS_kill`, `SYS_fstat`, `SYS_argvlen`, `SYS_argv`, `SYS_chdir`, `SYS_stat`, `SYS_chmod`, `SYS_utime`, `SYS_time`, `SYS_gettimeofday`, `SYS_times`, plus 5 more.

## Control Flow
The header is included by low-level syscall shims; there is no runtime flow, only preprocessor selection of numeric syscall identifiers.

## Dependencies
- No external include dependencies are visible beyond the file contents.

## Integration Points
- Shared by generic libgloss syscall shims and monitor/simulator interfaces that need stable syscall numbers.

## Risks
- Generic fallback behavior may be unsuitable for targets that expect real filesystem/syscall support.
- The file has no local unit-test harness in the source itself; validation is through target build/link and runtime smoke tests.

## Test/Build Signals
- Build signal: consumers compile with stable syscall macro definitions; changes are detected by syscall shim build failures or monitor ABI mismatches.
