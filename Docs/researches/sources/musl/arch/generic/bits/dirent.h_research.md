# Research: sources/musl/arch/generic/bits/dirent.h

## Purpose
This 11-line musl header provides generic fallback definitions for musl architectures that do not override this bits/header contract; it defines directory entry record layout fragments used by readdir/getdents integration. It belongs to the directory iteration surface and is consumed through musl's architecture-first include search.

## Important APIs/Data Structures
- No inline functions are declared in this file.
- `_DIRENT_HAVE_D_RECLEN`
- `_DIRENT_HAVE_D_OFF`
- `_DIRENT_HAVE_D_TYPE`
- `dirent`

Key extracted surface: macros/constants: `_DIRENT_HAVE_D_RECLEN`, `_DIRENT_HAVE_D_OFF`, `_DIRENT_HAVE_D_TYPE`; structures/unions: `dirent`.

## Control Flow
There is no standalone runtime control flow; the file participates in compile-time ABI selection and lets higher-level libc functions use the correct numeric constants or structure layouts.

## Dependencies
Used as the fallback include directory after the active architecture directory when no target-specific header exists.

## Integration Points
This file integrates with getdents, readdir, and dirent packing. In the build it is reached from the active architecture include directory and may shadow `arch/generic` definitions. Public headers under `include/` or internal files under `src/internal` consume the resulting constants, types, and helpers without needing to know which architecture supplied them.

## Risks
Layout drift breaks binary compatibility with the Linux kernel, debuggers, or public libc ABI. Incorrect numeric constants silently misroute syscalls, ioctl/fcntl flags, signal masks, or feature tests.

## Test/Build Signals
Build signal: compile musl for the selected ARCH and ensure public headers including this file compile with `-nostdinc` include ordering. Regression signal: compare generated headers and ABI constants against kernel UAPI expectations for this architecture.
