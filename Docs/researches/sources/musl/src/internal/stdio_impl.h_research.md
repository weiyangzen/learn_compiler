# Research: sources/musl/src/internal/stdio_impl.h

## Purpose

Defines musl's private `FILE` layout, stdio flags, lock macros, stream operation hooks, and fast unlocked getc/putc paths.

## Important APIs/Data Structures

Data structures: `struct _IO_FILE`, `struct __locale_struct`, `struct __pthread`.

Macros/constants: `_STDIO_IMPL_H`, `UNGET`, `FFINALLOCK(f)`, `FLOCK(f)`, `FUNLOCK(f)`, `F_PERM`, `F_NORD`, `F_NOWR`, `F_EOF`, `F_ERR`, `F_SVB`, `F_APP`, `MAYBE_WAITERS`, `feof(f)`, `ferror(f)`, `getc_unlocked(f)`, `putc_unlocked(c, f)`.

## Control Flow

The file is organized around conditional compatibility paths, iteration over tables/lists.

## Dependencies

Direct includes: `<stdio.h>`, `"syscall.h"`.

Subsystem dependency: private musl headers and hidden symbols; this surface is not a stable application ABI.

## Integration Points

Integrated through hidden/private musl references to `stdio_impl` and the declarations/macros in this file.

## Risks

Internal ABI risk: many fields/macros are shared across translation units and sometimes assembly, so layout or semantic changes can break unrelated libc components.

## Test/Build Signals

Build signal: consumers should compile with this private header/source and its architecture-specific includes present. Runtime signal: covered indirectly by libc subsystem tests that exercise the declared helpers and edge-case ABI assumptions.
