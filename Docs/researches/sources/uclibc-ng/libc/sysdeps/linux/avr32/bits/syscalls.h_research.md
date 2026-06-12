# Research: sources/uclibc-ng/libc/sysdeps/linux/avr32/bits/syscalls.h

## Purpose
Defines avr32 private libc `<bits/...>` ABI constants, types, or inline helpers for `syscalls`, matching Linux kernel and compiler expectations for this architecture.

## Important APIs / Data Structures
Key macros/constants: `_BITS_SYSCALLS_H`, `INTERNAL_SYSCALL_NCS`, `INTERNAL_SYSCALL_ERROR_P`, `LOAD_ARGS_0`, `ASM_ARGS_0`, `LOAD_ARGS_1`, `ASM_ARGS_1`, `LOAD_ARGS_2`, `ASM_ARGS_2`, `LOAD_ARGS_3`, `ASM_ARGS_3`, `LOAD_ARGS_4`, `ASM_ARGS_4`, `LOAD_ARGS_5`, `ASM_ARGS_5`, `LOAD_ARGS_6`, `ASM_ARGS_6`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Includes: `errno.h`.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<sys/syscall.h>`, `<setjmp.h>`, or other architecture wrappers; applications usually consume it through those public headers.

## Risks
Syscall register ordering and negative-error detection are ABI-critical; a one-register mismatch can silently corrupt every wrapper using these macros. Header constants and structure padding are ABI contracts; changing them can break binary compatibility even if C compilation still succeeds.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `avr32` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. Runtime signal: syscall wrapper tests should cover success, negative errno, and architecture-specific argument counts. No source-local test harness is present in the listed file.
