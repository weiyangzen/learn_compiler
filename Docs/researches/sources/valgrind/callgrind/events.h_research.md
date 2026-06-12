# Research: sources/valgrind/callgrind/events.h

## Purpose
This header defines Callgrind's event group, event set, cost-array, and event-mapping interfaces.

## Important APIs/Data Structures
Key structures are `EventGroup`, `EventSet`, `EventMappingEntry`, and `EventMapping`. APIs register groups with one to four event names, build sets by group ids, allocate/copy/add/zero costs, compute cost differences, and map event names to printable order.

## Control Flow
The header declares operations only. Runtime flow is implemented in `events.c`: register event groups, derive event sets from bitmasks, manipulate `ULong` counter arrays, then format event names and costs for dumps.

## Dependencies
It depends on `pub_tool_basics.h` and the `CLG_` prefix macro. It shares cost allocation with `costs.h` through implementation code.

## Integration Points
Cache simulation, branch simulation, system-time collection, BBCC accounting, and dump generation all use `EventSet` and cost helpers.

## Risks
`MAX_EVENTGROUP_COUNT` is fixed at 10, so event-set masks and table sizing depend on that limit. Lazy cost APIs treat null pointers as zero cost, which callers must handle consistently.

## Test/Build Signals
Compilation validates API consistency. Correct Callgrind output headers and totals validate event registration, mapping, and cost formatting.
