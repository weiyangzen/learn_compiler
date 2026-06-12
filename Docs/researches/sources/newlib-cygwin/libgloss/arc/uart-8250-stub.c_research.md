# Research: sources/newlib-cygwin/libgloss/arc/uart-8250-stub.c

## Purpose

`uart-8250-stub.c` provides non-console syscall stubs and process hooks for ARC UART-only runtimes.

## Important APIs and Data Structures

Important APIs are `_fstat`, `_isatty`, `_exit`, `_lseek`, `_close`, `_open`, `_kill`, `_getpid`, `_argc`, `_argvlen`, `_argv`, and `_getentropy`. It uses `_exit_halt` and `__MYPID`.

## Control Flow

`_fstat` reports a character device with block size 1024 and `_isatty` returns true. Unsupported file operations return `ENOSYS`. `_exit` halts through startup, `_kill` exits only for self, and argument APIs report no arguments.

## Dependencies

It depends on stat/unistd/string/errno headers and `glue.h`.

## Integration Points

This file combines with `uart-8250.c`, `sbrk.c`, and board setup objects to make a console-only libgloss runtime.

## Risks

Applications needing real files or entropy will fail with `ENOSYS`. The runtime assumes stdin/stdout/stderr are the only meaningful descriptors.

## Test and Build Signals

Build signals are complete syscall symbol resolution for UART specs. Runtime signals include console stdio working, file APIs failing predictably, and no startup arguments.
