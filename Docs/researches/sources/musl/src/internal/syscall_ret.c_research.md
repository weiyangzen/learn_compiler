# Research: sources/musl/src/internal/syscall_ret.c

## Purpose

Converts raw kernel syscall return values into libc returns by setting `errno` for negative error codes and returning `-1`.

## Important APIs/Data Structures

Functions and aliases: `__syscall_ret`.

## Control Flow

The file is organized around conditional compatibility paths, 2 return site(s).

## Dependencies

Direct includes: `<errno.h>`, `"syscall.h"`.

Subsystem dependency: private musl headers and hidden symbols; this surface is not a stable application ABI.

## Integration Points

Integrated through hidden/private musl references to `__syscall_ret` and the declarations/macros in this file.

## Risks

Internal ABI risk: many fields/macros are shared across translation units and sometimes assembly, so layout or semantic changes can break unrelated libc components.

## Test/Build Signals

Build signal: consumers should compile with this private header/source and its architecture-specific includes present. Runtime signal: covered indirectly by libc subsystem tests that exercise the declared helpers and edge-case ABI assumptions.
