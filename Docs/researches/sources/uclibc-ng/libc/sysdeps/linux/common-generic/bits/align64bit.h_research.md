# Research: sources/uclibc-ng/libc/sysdeps/linux/common-generic/bits/align64bit.h

## Purpose
Defines common-generic private libc `<bits/...>` ABI constants, types, or inline helpers for `align64bit`, matching Linux kernel and compiler expectations for this architecture.

## Important APIs / Data Structures
Data structures: `__longlong_aligned. Key macros/constants: _ALIGN_64_BIT_H`, `__ARCH_64BIT_ALIGNMENT__`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Dependencies are mostly implicit assembler, linker, compiler, and uClibc ABI conventions rather than C includes in this file.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<sys/syscall.h>`, `<setjmp.h>`, or other architecture wrappers; applications usually consume it through those public headers.

## Risks
Header constants and structure padding are ABI contracts; changing them can break binary compatibility even if C compilation still succeeds.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `common-generic` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. No source-local test harness is present in the listed file.
