# Research: sources/perfetto/include/perfetto/ext/base/flat_hash_map_v1.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/ext/base/flat_hash_map_v1.h`
- Existing open-addressing hashmap implementation with configurable probing (`LinearProbe`, `QuadraticProbe`, `QuadraticHalfProbe`) and optional `AppendOnly` mode. It stores tags, keys, and values in separate arrays and tracks `max_probe_length_`, tombstones, and load limits.
- Integration is the active `FlatHashMap` backend. Risks: manual lifetime management, probe/load heuristics affect performance/pathology behavior, and `AppendOnly` disables erase semantics entirely.
