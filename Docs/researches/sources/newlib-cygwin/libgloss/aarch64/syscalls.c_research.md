# Research: sources/newlib-cygwin/libgloss/aarch64/syscalls.c

## Purpose

`syscalls.c` implements the AArch64 rdimon syscall layer that maps newlib underscored system calls to Angel semihosting operations.

## Important APIs and Data Structures

Important APIs include `_read`, `_write`, `_open`, `_close`, `_lseek`, `_fstat`, `_stat`, `_unlink`, `_gettimeofday`, `_clock`, `_times`, `_isatty`, `_system`, `_rename`, `_sbrk`, `_getpid`, `_swiread`, `_swiwrite`, `_swiopen`, `_swiclose`, `_swilseek`, `initialise_monitor_handles`, `_get_semihosting_exts`, `_has_ext_exit_extended`, and `_has_ext_stdout_stderr`. The central data structure is `struct fdent openfiles[MAX_OPEN_FILES]`.

## Control Flow

Startup calls `initialise_monitor_handles`, which opens `:tt` and configures descriptor slots. File APIs translate user file descriptors through `findslot()`, construct semihosting parameter blocks, call `do_AngelSVC`, then update cached file position and errno. Feature detection reads `:semihosting-features` and caches extension bits. `_sbrk` grows heap from linker or monitor-provided boundaries.

## Dependencies

It depends on newlib headers, `svc.h`, `_REENT` initialization, linker symbols such as `__end__` and `__heap_limit`, and a monitor implementing Angel semihosting reasons.

## Integration Points

The file is the main implementation behind `librdimon.a`, used by stdio, filesystem calls, time functions, command execution, and memory allocation in semihosted programs.

## Risks

Risks include fixed `MAX_OPEN_FILES`, fragile stdout/stderr feature fallback, `int pos` tracking for offsets, monitor-specific return conventions, and heap growth collision with stack if memory metadata is wrong.

## Test and Build Signals

Build signals are a complete rdimon archive with all underscored symbols resolved. Runtime signals include working stdio, open/read/write/lseek/close, `errno` propagation, feature-file parsing, monotonic time/times values, and safe malloc via `_sbrk`.
