# Research: sources/valgrind/coregrind/pub_core_xarray.h

## Purpose
This header exposes the expandable-array API to core code by forwarding to `pub_tool_xarray.h`. It exists as the core-side include point for a shared simple array structure whose elements can be appended.

## Important APIs/Data Structures
- Actual `XArray` data structures and functions are defined in `pub_tool_xarray.h`.
- This header has no core-only exports.
- The module purpose comment describes append-oriented expandable arrays.

## Control Flow
Core code includes this wrapper and uses the shared XArray API for dynamic arrays. Growth, indexing, ownership, and destruction behavior are provided by the tool-facing header and implementation.

## Dependencies
The only direct dependency is `pub_tool_xarray.h`.

## Integration Points
The wrapper lets both tools and core subsystems share the same expandable-array abstraction. It is useful where a simple appendable collection is preferable to hand-managed buffers.

## Risks
API or allocation-semantics changes in `pub_tool_xarray.h` affect core users too. Since the header contains no additional guards beyond inclusion, misuse risks are those of the shared API: stale element pointers after growth, wrong element sizes, or missing destruction.

## Test/Build Signals
Compile signals come from all XArray users. Runtime signals include tests or code paths that append many elements, access by index, and free arrays without leaks or invalid memory access.
