# Research: sources/perfetto/src/profiling/smaps/smaps_unittest.cc

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/profiling/smaps/smaps_unittest.cc`
End-to-end tests feed synthetic smaps text through `ParseAndSerializeSmaps()` using a pipe-backed `FILE*`, then decode the resulting trace proto. Coverage verifies default aggregated mode, selective field capture from config, and unaggregated mode with repeated mapping names. The large fixture demonstrates how unnamed mappings intern as empty string id `0` and how aggregation order follows `string_table` order. Risk gap: tests do not probe malformed input, unexpected kernel fields, or extremely large string tables.
