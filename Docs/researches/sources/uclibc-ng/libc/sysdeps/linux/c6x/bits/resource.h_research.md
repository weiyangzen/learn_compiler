# Research: sources/uclibc-ng/libc/sysdeps/linux/c6x/bits/resource.h

## Purpose
Defines c6x private libc `<bits/...>` ABI constants, types, or inline helpers for `resource`, matching Linux kernel and compiler expectations for this architecture.

## Important APIs / Data Structures
Data structures: `rlimit`, `rlimit64`, `rusage`, `timeval. Key macros/constants: RLIMIT_CPU`, `RLIMIT_FSIZE`, `RLIMIT_DATA`, `RLIMIT_STACK`, `RLIMIT_CORE`, `RLIMIT_RSS`, `RLIMIT_NOFILE`, `RLIMIT_OFILE`, `RLIMIT_AS`, `RLIMIT_NPROC`, `RLIMIT_MEMLOCK`, `RLIMIT_LOCKS`, `RLIMIT_NLIMITS`, `RLIM_NLIMITS`, `RLIM_INFINITY`, `RLIM64_INFINITY`, `RLIM_SAVED_MAX`, `RLIM_SAVED_CUR`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Includes: `bits/types.h`, `bits/time.h`.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<sys/syscall.h>`, `<setjmp.h>`, or other architecture wrappers; applications usually consume it through those public headers.

## Risks
Header constants and structure padding are ABI contracts; changing them can break binary compatibility even if C compilation still succeeds.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `c6x` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. No source-local test harness is present in the listed file.
