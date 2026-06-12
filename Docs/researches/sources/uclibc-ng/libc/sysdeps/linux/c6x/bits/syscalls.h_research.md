# Research: sources/uclibc-ng/libc/sysdeps/linux/c6x/bits/syscalls.h

## Purpose
Defines c6x private libc `<bits/...>` ABI constants, types, or inline helpers for `syscalls`, matching Linux kernel and compiler expectations for this architecture.

## Important APIs / Data Structures
C entry points or helpers: `name. Key macros/constants: _BITS_SYSCALLS_H`, `SYS_ify`, `__SYSCALL_STRING`, `__SYSCALL_RES_CHECK`, `__SYSCALL_CLOBBERS`, `__SYSCALL_RETURN`, `DEBUG_SYSCALL`, `INLINE_SYSCALL`, `INLINE_SYSCALL_NOERR`, `INTERNAL_SYSCALL_DECL`, `INTERNAL_SYSCALL`, `INTERNAL_SYSCALL_NCS`, `INTERNAL_SYSCALL_ERROR_P`, `INTERNAL_SYSCALL_ERRNO`, `CALL_ERRNO_LOCATION`, `__CLONE_SYSCALL_STRING`, `INLINE_CLONE_SYSCALL`, `LOAD_ARGS_0. Kernel syscall references: syscall_name`, `clone`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Includes: `errno.h. Depends on Linux syscall numbers/semantics for syscall_name`, `clone`.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<sys/syscall.h>`, `<setjmp.h>`, or other architecture wrappers; applications usually consume it through those public headers.

## Risks
Syscall register ordering and negative-error detection are ABI-critical; a one-register mismatch can silently corrupt every wrapper using these macros. Header constants and structure padding are ABI contracts; changing them can break binary compatibility even if C compilation still succeeds.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `c6x` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. Runtime signal: syscall wrapper tests should cover success, negative errno, and architecture-specific argument counts. No source-local test harness is present in the listed file.
