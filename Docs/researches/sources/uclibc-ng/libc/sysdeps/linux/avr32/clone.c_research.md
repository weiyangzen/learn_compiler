# Research: sources/uclibc-ng/libc/sysdeps/linux/avr32/clone.c

## Purpose
Implements the avr32 `clone` wrapper, arranging child stack/function startup arguments around the kernel clone ABI.

## Important APIs / Data Structures
C entry points or helpers: `clone`.

## Control Flow
`clone` validates function and stack arguments, prepares a child stack frame containing function argument and exit path, performs the clone syscall, and in the child calls the function before exiting.

## Dependencies
Includes: `sched.h`, `errno.h`, `sys/syscall.h`, `unistd.h`.

## Integration Points
Exports or defines `clone` for libc internals, public ABI symbols, or linker-visible startup/runtime entry points in the avr32 port.

## Risks
The wrapper is thin over kernel ABI behavior, so argument width, stack alignment, and errno translation must be tested on the target architecture.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `avr32` target build. Runtime signal: syscall wrapper tests should cover success, negative errno, and architecture-specific argument counts. No source-local test harness is present in the listed file.
