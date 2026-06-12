# Research: sources/uclibc-ng/libc/sysdeps/linux/bfin/bits/syscalls.h

## Purpose
Defines bfin private libc `<bits/...>` ABI constants, types, or inline helpers for `syscalls`, matching Linux kernel and compiler expectations for this architecture.

## Important APIs / Data Structures
Key macros/constants: `_BITS_SYSCALLS_H`, `INTERNAL_SYSCALL_NCS`, `ASMFMT_0`, `ASMFMT_1`, `ASMFMT_2`, `ASMFMT_3`, `ASMFMT_4`, `ASMFMT_5`, `ASMFMT_6`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Dependencies are mostly implicit assembler, linker, compiler, and uClibc ABI conventions rather than C includes in this file.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<sys/syscall.h>`, `<setjmp.h>`, or other architecture wrappers; applications usually consume it through those public headers.

## Risks
Syscall register ordering and negative-error detection are ABI-critical; a one-register mismatch can silently corrupt every wrapper using these macros. Header constants and structure padding are ABI contracts; changing them can break binary compatibility even if C compilation still succeeds.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `bfin` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. Runtime signal: syscall wrapper tests should cover success, negative errno, and architecture-specific argument counts. No source-local test harness is present in the listed file.
