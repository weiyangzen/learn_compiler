# Research: sources/perfetto/src/profiling/smaps/smaps.cc

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/profiling/smaps/smaps.cc`
Implements parsing and compact serialization of `/proc/<pid>/smaps`. `StringInterner` stabilizes mapping names, `Vma` stores selected per-region counters, `kSmapsFieldDefs` ties config enums to struct fields and output proto field ids, and `ParseAndSerializeSmaps()` optionally aggregates by mapping name before emitting packed repeated fields. The parser distinguishes VMA header lines from metric lines by colon/space position and only parses requested fields, defaulting to `Size`, `Rss`, `Anonymous`, and `Swap`. Risks are text-format sensitivity to kernel smaps formatting, lossy aggregation by name, and reliance on `strtoull` permissiveness for `kB` suffices.
