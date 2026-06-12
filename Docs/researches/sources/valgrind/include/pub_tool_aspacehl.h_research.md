# Research: sources/valgrind/include/pub_tool_aspacehl.h

## Purpose
This public tool header exposes a high-level convenience service layered above the address-space manager: obtaining a dynamically allocated list of segment start addresses for selected segment kinds.

## Important APIs/Data Structures
The only exported API is `Addr* VG_(get_segment_starts)(UInt kind_mask, Int* n_acquired)`. The `kind_mask` matches address-space segment kinds, and `n_acquired` receives the number of returned addresses.

## Control Flow
Callers pass a mask of desired segment kinds. The function allocates and returns a vector of starts and writes the count. The caller is responsible for freeing the returned vector.

## Dependencies
It includes `pub_tool_basics.h` for `VG_`, `Addr`, `UInt`, and `Int`. The comments state it requires `m_mallocfree` to be running.

## Integration Points
Tools that need to scan mapped segments can use this helper instead of directly managing the two-pass `VG_(am_get_segment_starts)` protocol from `pub_tool_aspacemgr.h`.

## Risks
Because the function allocates, it is only safe after Valgrind's malloc/free module is active. Segment state can change concurrently, so callers should treat the returned list as a snapshot.

## Test/Build Signals
Build signal is successful inclusion by tools. Runtime signal is a correctly sized, freeable vector matching the requested segment-kind mask.
