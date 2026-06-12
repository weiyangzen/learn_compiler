# Research: sources/valgrind/callgrind/costs.c

## Purpose
This module implements chunked allocation for Callgrind cost arrays, reducing allocation overhead for many small `ULong` counter blocks.

## Important APIs/Data Structures
It defines `COSTCHUNK_SIZE`, global counters `CLG_(costarray_entries)` and `CLG_(costarray_chunks)`, and static pointers `cost_chunk_base` and `cost_chunk_current`. The main API is `CLG_(get_costarray)(Int size)`.

## Control Flow
When a caller requests a cost array, the allocator checks whether the current chunk has enough remaining entries. If not, it allocates a new `CostChunk`, links it, and updates the chunk counter. It then returns a pointer into the current chunk and advances `used`.

## Dependencies
It includes `global.h` and `pub_tool_mallocfree.h`, using `CLG_MALLOC` and `CLG_ASSERT`.

## Integration Points
`events.c` allocates event-set costs through this path, and `bbcc.c` allocates per-BBCC instruction costs.

## Risks
The code asserts `size < COSTCHUNK_SIZE`, so oversized event layouts would fail. Individual arrays are not independently freeable, so memory lifetime is effectively tool lifetime.

## Test/Build Signals
Stable Callgrind runs with many BBCCs/events and sensible `costarray_chunks` statistics indicate the allocator is functioning.
