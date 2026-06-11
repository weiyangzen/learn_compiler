# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/network_packets.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/network_packets.sql`
Purpose: exposes intrinsic Android packet events and provides generic overlap/uptime-cost macros for network activity. Key symbols: `android_network_packets`, `_add_overlap_group_id`, `android_network_uptime_spans`, `android_network_uptime_cost`; dependency is `std.metasql.unparenthesize`. Integration role: combines a normalized packet view with reusable SQL building blocks for modeling interface active time. Risks/study: uptime modeling is heuristic and timeout-based; overlap grouping assumes input rows carry `ts`, `dur`, `packet_count`, and partition columns consistently.
