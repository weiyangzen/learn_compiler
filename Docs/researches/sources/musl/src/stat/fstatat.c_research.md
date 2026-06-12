# Research: sources/musl/src/stat/fstatat.c

## Purpose

Implements the musl `fstatat` entry point as a thin wrapper around file status, permission, node, timestamp, or filesystem-stat kernel interfaces.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `fstatat_statx()`, `fstatat_kstat()`, `__fstatat()`, `fstatat()`.

Data structures declared or defined here include: `struct statx`.

Important macros/constants in this file include: `_BSD_SOURCE`.

Kernel-facing API names referenced in the implementation include: `SYS_statx`, `SYS_fstatat`, `SYS_fstat`, `SYS_fcntl`, `SYS_stat`, `SYS_lstat`.

## Control Flow

Control usually consists of translating the public libc call to the closest *at or direct kernel syscall form, applying flags such as AT_SYMLINK_NOFOLLOW or AT_FDCWD where needed, and returning the syscall result. Timestamp and filesystem-stat wrappers copy or pass through structured kernel-visible data.

## Dependencies

Included headers: `<sys/stat.h>`, `<string.h>`, `<fcntl.h>`, `<errno.h>`, `<stdint.h>`, `<sys/sysmacros.h>`, `"syscall.h"`, `"kstat.h"`.

Runtime/library helpers referenced include: `syscall`, `__syscall`, `fcntl`.

Kernel ABI dependencies include: `SYS_statx`, `SYS_fstatat`, `SYS_fstat`, `SYS_fcntl`, `SYS_stat`, `SYS_lstat`.

Behavior depends on weak aliases for public or compatibility symbols, conditional compilation paths, errno/error propagation.

## Integration Points

Symbols such as `fstatat_statx`, `fstatat_kstat`, `__fstatat`, `fstatat` integrate this file with filesystem-facing libc calls and the Linux VFS/stat/timestamp syscall ABI.

## Risks

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

## Test/Build Signals

- Build signal: `sources/musl/src/stat/fstatat.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: filesystem wrappers match expected mode, ownership, timestamp, symlink, *at, and error behavior on files, directories, FIFOs, and missing paths.
