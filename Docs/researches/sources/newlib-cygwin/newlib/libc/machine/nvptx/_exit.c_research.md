# Research: sources/newlib-cygwin/newlib/libc/machine/nvptx/_exit.c

## Purpose

`_exit.c` implements NVPTX process/thread termination semantics for newlib.

## Important APIs and Data Structures

The exported API is `_exit(int)` with `noreturn`. It also weakly defines `int *__exitval_ptr`, used by crt0-style startup to receive the exit status.

## Control Flow

If `__exitval_ptr` is present, `_exit` stores the status and repeatedly emits PTX `exit;`. Without that pointer, it maps exit to `abort()` for offloaded regions.

## Dependencies

It depends on `<unistd.h>`, `<stdlib.h>`, PTX inline assembly, weak definition support as available on NVPTX, and `abort`.

## Integration Points

This is the low-level termination hook used by libc `exit` on NVPTX targets and by offloaded code that cannot terminate the host process normally.

## Risks

Calling exit inside an offloaded region becomes an abort path. If startup fails to initialize `__exitval_ptr`, normal program termination semantics are lost.

## Test and Build Signals

Build signals are a single `_exit` and weak `__exitval_ptr` symbol. Runtime signals are stored exit status under crt0 and trap/abort behavior in offload-only contexts.
