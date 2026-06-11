# Research: sources/perfetto/src/traced/probes/packages_list/packages_list_data_source.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/packages_list/packages_list_data_source.cc`
Purpose: reads `/data/system/packages.list`, filters packages by exact names and/or regexes, and emits package metadata either once at startup or incrementally when UIDs show CPU activity. It supports an “only write on CPU use every N ms” mode backed by `AndroidCpuPerUidPoller`.

Important symbols/configuration: `ParsePackagesListStream` precompiles regex filters and inserts matching `Package`s into an `unordered_multimap<uint64_t, Package>` keyed by UID; config `only_write_on_cpu_use_every_ms` is clamped to at least 60 s, with `0` meaning write everything immediately. In polling mode, the first poll is ignored to avoid stale historical CPU usage, then newly seen UIDs trigger incremental packet emission. Risks/study notes: `packages_parse_error_` and `packages_read_error_` are set from filesystem parsing but the header shows no in-class initialization, so constructor/startup correctness depends on normal assignment before reads; `WriteIncrementalPacket` creates a packet but never explicitly finalizes or flushes it in the shown code, which deserves follow-up in surrounding writer semantics.
