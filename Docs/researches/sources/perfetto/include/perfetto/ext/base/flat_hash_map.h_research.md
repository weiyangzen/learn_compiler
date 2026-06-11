# Research: sources/perfetto/include/perfetto/ext/base/flat_hash_map.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/ext/base/flat_hash_map.h`
- Introduces `FlatHashMapV2`, a newer Swiss-table-style hashmap with control bytes, SIMD/SWAR probing groups, tombstones, heterogeneous lookup support, and open addressing; but the public alias `FlatHashMap` still points to `FlatHashMapV1`. It depends on `bits.h`, `murmur_hash.h`, `StringView`, and compiler/perf macros.
- Integration role is experimental/performance-oriented container evolution. Risks: complex manual memory/control-byte management, subtle tombstone/clone/probing invariants, and ABI/user expectations are intentionally conservative since the default alias has not switched yet.
