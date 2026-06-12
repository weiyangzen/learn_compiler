# Research: sources/musl/src/stat/futimesat.c

## Purpose

Implements the musl `futimesat` entry point as a thin wrapper around file status, permission, node, timestamp, or filesystem-stat kernel interfaces.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `__futimesat()`, `futimesat()`.

Important macros/constants in this file include: `_GNU_SOURCE`.

## Control Flow

Control usually consists of translating the public libc call to the closest *at or direct kernel syscall form, applying flags such as AT_SYMLINK_NOFOLLOW or AT_FDCWD where needed, and returning the syscall result. Timestamp and filesystem-stat wrappers copy or pass through structured kernel-visible data.

## Dependencies

Included headers: `<sys/time.h>`, `<sys/stat.h>`, `<errno.h>`, `"syscall.h"`.

Runtime/library helpers referenced include: `syscall`.

Behavior depends on weak aliases for public or compatibility symbols, errno/error propagation.

## Integration Points

Symbols such as `__futimesat`, `futimesat` integrate this file with filesystem-facing libc calls and the Linux VFS/stat/timestamp syscall ABI.

## Risks

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

## Test/Build Signals

- Build signal: `sources/musl/src/stat/futimesat.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: filesystem wrappers match expected mode, ownership, timestamp, symlink, *at, and error behavior on files, directories, FIFOs, and missing paths.
