# Research: sources/valgrind/include/pub_tool_aspacemgr.h

## Purpose
This public tool header defines Valgrind's address-space segment model and exposes read/query/allocation helpers from the address-space manager.

## Important APIs/Data Structures
`SegKind` is a one-hot enum for free, anonymous client/Valgrind, file client/Valgrind, shared-memory client, and reservation segments. `ShrinkMode` describes reservation resizing. `NSegment` stores extent, kind, shrink mode, file identity, permissions, translation flag, client-heap flag, and OS-specific fields. Exported APIs include `VG_(am_get_segment_starts)`, `VG_(am_find_nsegment)`, `VG_(am_get_filename)`, `VG_(am_is_valid_for_client)`, `VG_(am_shadow_alloc)`, and `VG_(am_munmap_valgrind)`.

## Control Flow
Tools can query segment starts with a caller-provided buffer, retrying when `VG_(am_get_segment_starts)` returns a negative required size. They can find the segment containing an address, inspect filenames, validate client accessibility for an address range, allocate shadow memory, and unmap Valgrind-owned mappings.

## Dependencies
It includes `pub_tool_basics.h` and relies on Valgrind core types such as `Addr`, `SizeT`, `UInt`, `ULong`, `Off64T`, `SysRes`, `Bool`, and `HChar`. Permission checks use VKI protection constants such as `VKI_PROT_NONE`.

## Integration Points
Address diagnostics, memory tools, stack unwind checks, and shadow-memory allocators depend on this interface. `pub_tool_addrinfo.h` uses `SegKind` in its segment-kind address descriptions.

## Risks
`NSegment` pointers returned by `VG_(am_find_nsegment)` point to read-only manager-owned data and must not be modified or retained across changes blindly. The segment-start API is intentionally two-pass to avoid allocation races, so callers must handle negative returns correctly.

## Test/Build Signals
Compilation of public tool users validates the header contract. Runtime signals include correct address classification, valid-client-memory checks, and successful shadow allocation/unmapping without corrupting the segment array.
