# Research: sources/uclibc-ng/libc/sysdeps/linux/avr32/bits/fcntl.h

## Purpose
Defines avr32 private libc `<bits/...>` ABI constants, types, or inline helpers for `fcntl`, matching Linux kernel and compiler expectations for this architecture.

## Important APIs / Data Structures
Data structures: `flock`, `flock64. Key macros/constants: O_ACCMODE`, `O_RDONLY`, `O_WRONLY`, `O_RDWR`, `O_CREAT`, `O_EXCL`, `O_NOCTTY`, `O_TRUNC`, `O_APPEND`, `O_NONBLOCK`, `O_NDELAY`, `O_SYNC`, `O_ASYNC`, `O_DIRECTORY`, `O_NOFOLLOW`, `O_CLOEXEC`, `O_DIRECT`, `O_NOATIME`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Includes: `sys/types.h`, `bits/uio.h`, `bits/fcntl-linux.h`.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<sys/syscall.h>`, `<setjmp.h>`, or other architecture wrappers; applications usually consume it through those public headers.

## Risks
Header constants and structure padding are ABI contracts; changing them can break binary compatibility even if C compilation still succeeds.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `avr32` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. No source-local test harness is present in the listed file.
