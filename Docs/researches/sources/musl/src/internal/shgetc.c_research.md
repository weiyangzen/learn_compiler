# Research: sources/musl/src/internal/shgetc.c

## Purpose

Implements the shared `shgetc` buffered input primitive used by scanf/strtod-style tokenizers to read with a limit and pushback accounting.

## Important APIs/Data Structures

Functions and aliases: `__shlim`, `__shgetc`.

## Control Flow

The file is organized around conditional compatibility paths, 2 return site(s).

## Dependencies

Direct includes: `"shgetc.h"`.

Subsystem dependency: private musl headers and hidden symbols; this surface is not a stable application ABI.

## Integration Points

Integrated through hidden/private musl references to `__shgetc` and the declarations/macros in this file.

## Risks

Internal ABI risk: many fields/macros are shared across translation units and sometimes assembly, so layout or semantic changes can break unrelated libc components.

## Test/Build Signals

Build signal: consumers should compile with this private header/source and its architecture-specific includes present. Runtime signal: covered indirectly by libc subsystem tests that exercise the declared helpers and edge-case ABI assumptions.
