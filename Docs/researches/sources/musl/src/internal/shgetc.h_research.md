# Research: sources/musl/src/internal/shgetc.h

## Purpose

Declares the `shgetc` interface and macros for scanner-style input from either FILE streams or caller-provided strings.

## Important APIs/Data Structures

Macros/constants: `shcnt(f)`, `shlim(f, lim)`, `shgetc(f)`, `shunget(f)`, `sh_fromstring(f, s)`.

## Control Flow

The file is organized around iteration over tables/lists.

## Dependencies

Direct includes: `"stdio_impl.h"`.

Subsystem dependency: private musl headers and hidden symbols; this surface is not a stable application ABI.

## Integration Points

Integrated through hidden/private musl references to `shgetc` and the declarations/macros in this file.

## Risks

Internal ABI risk: many fields/macros are shared across translation units and sometimes assembly, so layout or semantic changes can break unrelated libc components.

## Test/Build Signals

Build signal: consumers should compile with this private header/source and its architecture-specific includes present. Runtime signal: covered indirectly by libc subsystem tests that exercise the declared helpers and edge-case ABI assumptions.
