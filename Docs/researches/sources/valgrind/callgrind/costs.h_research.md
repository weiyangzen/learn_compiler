# Research: sources/valgrind/callgrind/costs.h

## Purpose
This header declares Callgrind's chunked allocation interface for arrays of 64-bit event costs.

## Important APIs/Data Structures
It defines `CostChunk` with `size`, `used`, linked-list pointers, and flexible `ULong data[0]`. It declares global counters `CLG_(costarray_entries)` and `CLG_(costarray_chunks)`, plus `ULong* CLG_(get_costarray)(Int size)`.

## Control Flow
The header itself has no execution flow. Consumers request contiguous `ULong` slices sized to an event set or basic block cost layout.

## Dependencies
It depends on `pub_tool_basics.h` and the `CLG_` symbol-prefix macro.

## Integration Points
`events.c`, `bbcc.c`, and other modules use `CLG_(get_costarray)` to store event counters without per-counter allocation overhead.

## Risks
The flexible-array structure requires allocation with extra bytes. Callers must know the exact number of `ULong` entries they need and must not free individual slices.

## Test/Build Signals
Successful compilation with `costs.c` and stable Callgrind execution indicate allocation contracts are respected.
