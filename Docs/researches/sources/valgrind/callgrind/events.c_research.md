# Research: sources/valgrind/callgrind/events.c

## Purpose
This module implements event registration, event-set construction, cost-array arithmetic, and event/cost formatting for Callgrind.

## Important APIs/Data Structures
Static state includes `eventGroup[MAX_EVENTGROUP_COUNT]`, `eventSetTable[MAX_EVENTSET_COUNT]`, and `eventSets_initialized`. Public APIs include `CLG_(register_event_group*)`, `CLG_(get_event_set*)`, `CLG_(add_event_group*)`, `CLG_(add_event_set)`, cost operations such as `CLG_(add_diff_cost_lz)`, and mapping functions such as `CLG_(eventmapping_as_string)`.

## Control Flow
Initialization clears group and set tables lazily. Event groups are registered by id, event sets are interned by bitmask, costs are manipulated by iterating event-set size or shared group masks, and mappings are formatted through Valgrind `XArray` buffers.

## Dependencies
It includes `global.h`, uses the cost allocator through `CLG_(get_costarray)`, and relies on Valgrind allocation/string helpers.

## Integration Points
Instrumentation and simulation modules define event groups; runtime accounting updates costs; `dump.c` asks for mapped event names and mapped cost strings.

## Risks
Event ids must remain within `MAX_EVENTGROUP_COUNT`, and event-set masks assume `MAX_EVENTSET_COUNT == 2**MAX_EVENTGROUP_COUNT`. Null cost pointers mean zero cost in many functions, so callers must not confuse lazy absence with missing data.

## Test/Build Signals
Correct `events:` headers, `summary:` lines, call costs, and totals in Callgrind output validate this module.
