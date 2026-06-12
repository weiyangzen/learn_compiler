# Research: sources/llvm-project/polly/lib/External/isl/include/isl/flow.h

## Purpose
`flow.h` declares isl's dataflow/dependence analysis interfaces. It covers both lower-level map-based access information and higher-level union-map access information that can compute must/may dependences and no-source accesses under schedules and restrictions.

## Important APIs/Data Structures
The file defines callback types `isl_access_level_before` and `isl_access_restrict`. Opaque types include `isl_restriction`, `isl_access_info`, `isl_flow`, `isl_union_access_info`, and `isl_union_flow`. Restriction constructors include `isl_restriction_empty`, `none`, `input`, and `output`. `isl_access_info_alloc`, `set_restrict`, `add_source`, and `compute_flow` build low-level flow computations. `isl_flow_foreach` iterates dependences and `isl_flow_get_no_source` queries no-source maps. The union interface builds from a sink union map, attaches must/may sources, kills, schedules, or schedule maps, then computes an `isl_union_flow` whose getter APIs expose must, may, full must, full may, and no-source union maps.

## Control Flow
For map-level analysis, callers allocate an `isl_access_info` from a sink, optional ordering callback, and source capacity, add source maps with must/may classification, optionally install a restriction callback, and call `isl_access_info_compute_flow`. The resulting `isl_flow` can be iterated or queried for no-source dependences. For union-level analysis, callers start with `isl_union_access_info_from_sink`, set source/kill/schedule inputs, and call `isl_union_access_info_compute_flow`, then retrieve dependence maps from the resulting `isl_union_flow`.

## Dependencies
The header includes `stdio.h`, `isl/set_type.h`, `isl/map_type.h`, `isl/union_set_type.h`, `isl/union_map_type.h`, `isl/schedule.h`, and `isl/printer.h`. These dependencies define the mathematical domains, access relations, schedule representation, file input, and printer serialization needed by the flow APIs.

## Integration Points
This interface is a central integration point between Polly/isl schedule representations and memory access relations. It accepts user pointers on sinks/sources and callbacks so clients can bind dependence results back to their own statements or access records. The exported union APIs are suitable for external users, while the older `isl_union_map_compute_flow` convenience function exposes a direct relation-to-relation computation path.

## Risks
Correctness depends on matching source, sink, kill, and schedule spaces. The `isl_access_level_before` callback encodes textual order and shared iterator depth as an integer, so an incorrect callback can change dependence classification. Must/may flags and no-source queries are integer-selected in the low-level API, making misuse possible. Ownership is transfer-heavy: many setters take ownership of maps/schedules and return a possibly new access object.

## Test/Build Signals
Tests should compile users of both low-level and union-level APIs, then validate simple read-after-write, may-source, kill, and no-source scenarios. Serialization tests should exercise `isl_union_access_info_read_from_file`, printing, and `to_str`. Build regressions often show up as missing type declarations from map, set, union-map, schedule, or printer headers.
