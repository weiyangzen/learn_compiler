# Research: sources/uclibc-ng/libc/sysdeps/linux/c6x/bits/ipc.h

## Purpose
Defines c6x private libc `<bits/...>` ABI constants, types, or inline helpers for `ipc`, matching Linux kernel and compiler expectations for this architecture.

## Important APIs / Data Structures
Data structures: `ipc_perm. Key macros/constants: IPC_CREAT`, `IPC_EXCL`, `IPC_NOWAIT`, `IPC_RMID`, `IPC_SET`, `IPC_STAT`, `IPC_INFO`, `IPC_PRIVATE`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Includes: `bits/types.h`.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<sys/syscall.h>`, `<setjmp.h>`, or other architecture wrappers; applications usually consume it through those public headers.

## Risks
Header constants and structure padding are ABI contracts; changing them can break binary compatibility even if C compilation still succeeds.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `c6x` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. No source-local test harness is present in the listed file.
