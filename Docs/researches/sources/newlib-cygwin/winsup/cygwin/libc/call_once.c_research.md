# Research: sources/newlib-cygwin/winsup/cygwin/libc/call_once.c

## Purpose

`sources/newlib-cygwin/winsup/cygwin/libc/call_once.c` implements the C11 threads `call_once` primitive using pthread once control.

## Important APIs/Data Structures

`call_once(once_flag *, void (*)(void))`, `pthread_once`, and the `once_flag`/`ONCE_FLAG_INIT` representation from `threads.h`.

## Control Flow

`call_once` directly invokes `pthread_once` with the supplied flag and function, relying on the representation compatibility provided by `threads.h`.

## Dependencies

Direct include dependencies are `sys/cdefs.h`, `pthread.h`, `threads.h`. The file also depends on stable Cygwin/newlib type definitions and any provider headers named by those includes.

## Integration Points

This file is linked into the Cygwin runtime/libc support layer and is reached by applications through the public function names it implements.

## Risks

Risks cluster around ABI compatibility, errno/LastError mapping, pointer or buffer lifetime, thread cancellation or signal interruption, and preserving historical behavior expected by existing Cygwin binaries.

## Test/Build Signals

Build signals are successful C/C++ compilation and link of the Cygwin runtime/libc object containing `call_once.c`; runtime signals are focused tests of the exported functions and edge-case error paths.
