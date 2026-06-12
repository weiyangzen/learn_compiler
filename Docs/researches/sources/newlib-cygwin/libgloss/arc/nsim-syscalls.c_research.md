# Research: sources/newlib-cygwin/libgloss/arc/nsim-syscalls.c

## Purpose

`nsim-syscalls.c` implements the ARC nSIM/CGEN syscall layer for simulator-backed bare-metal programs.

## Important APIs and Data Structures

Important APIs include generated `read`, `write`, `unlink`, `lseek`, `gettimeofday`, `time`, `close`, `times`, `rmdir`, `getcwd`, and custom `_open`, `_exit`, `_isatty`, `_getpid`, `_kill`, `_stat`, `_lstat`, and `_fstat`. It uses `translate_stat` and `struct nsim_stat`.

## Control Flow

Simple syscalls are generated through `_syscall*` macros. `_open` translates newlib flags to old ARC Linux/nSIM flags before issuing the syscall. `_exit` halts through `_exit_halt`. Stat functions call the simulator using `struct nsim_stat` and map fields into newlib `struct stat`.

## Dependencies

It depends on newlib syscall headers, `glue.h`, `nsim-syscall.h`, `arc-timer.h`, errno, and `_exit_halt` from startup assembly.

## Integration Points

This file is the main syscall backend for `libnsim.a` and supports simulator file I/O, time, process stubs, and metadata.

## Risks

Flag and stat translation are compatibility-sensitive. Exposing host `kill` is intentionally avoided. Unsupported simulator calls differ between nSIM and CGEN.

## Test and Build Signals

Build signals are resolved POSIX-like hooks in `libnsim.a`. Runtime signals include simulator read/write/open/stat behavior, safe `_kill` self-exit, and expected `isatty` results via fstat.
