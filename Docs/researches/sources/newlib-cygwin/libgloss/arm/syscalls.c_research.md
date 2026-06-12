# Research: sources/newlib-cygwin/libgloss/arm/syscalls.c

## Purpose
This is the generic ARM semihosting syscall implementation for newlib/libgloss, covering file I/O, time, heap growth, terminal checks, process stubs, and semihosting feature discovery.

## Important APIs/Data Structures
It maintains monitor file handles in a fixed `openfiles[MAX_OPEN_FILES]` table with `findslot`, `newslot`, and `initialise_monitor_handles`. It exposes `_read`, `_write`, `_open`, `_close`, `_lseek`, `_sbrk`, `_fstat`, `_stat`, `_unlink`, `_gettimeofday`, `_clock`, `_times`, `_isatty`, `_system`, `_rename`, `_getpid`, and `_link`. Semihosting helpers include `_get_semihosting_exts`, `_has_ext_exit_extended`, `_has_ext_stdout_stderr`, `get_errno`, `error`, and `checkerror`.

## Control Flow
Initialization opens standard streams through semihosting and records handles. Each syscall translates newlib arguments into Angel semihosting argument blocks, invokes `do_AngelSWI`, then maps monitor errors to `errno`. Read/write functions handle monitor conventions where returned byte counts may represent bytes not processed. `_sbrk` grows from `end` while checking stack collision. Time functions use semihosting clock/time reasons, and unsupported calls return appropriate errors.

## Dependencies
It includes newlib and POSIX headers plus `swi.h`. It depends on `do_AngelSWI`, linker symbol `end`, stack pointer access, semihosting reason codes, and monitor feature-file behavior.

## Integration Points
`crt0.S` calls `initialise_monitor_handles` in monitor builds. Newlib calls the underscore syscall names. `swi.h` supplies feature bits and trap instruction details.

## Risks
The fixed open-file table can exhaust or desynchronize from monitor handles. Semihosting behavior varies across debuggers, especially feature probing and stdout/stderr separation. `_sbrk` stack collision checks are simple and architecture-dependent. File mode translation is manual and easy to regress.

## Test/Build Signals
Tests should cover monitor handle initialization, stdio read/write, open/close slot reuse, seek/stat/isatty, errno propagation, `_sbrk` collision behavior, and semihosting feature-file fallback.
