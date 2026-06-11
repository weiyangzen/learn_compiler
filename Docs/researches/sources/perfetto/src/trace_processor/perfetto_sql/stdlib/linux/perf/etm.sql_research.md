# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/perf/etm.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/perf/etm.sql`
Purpose: decode ETM chunk metadata into file-relative instruction addresses.

Important symbols/configuration: `_linux_perf_etm_metadata(chunk_id)` joins decoded instructions to `stack_profile_mapping`, intrinsic ELF metadata, and file names; `rel_pc` calculation adjusts raw address by mapping start, exact offset, and ELF load bias.

Dependencies: ETM intrinsics/tables, `stack_profile_mapping`, ELF/file intrinsics; module only built when ETM importer enabled.

Integration role: symbolization aid for ETM instruction streams.

Risks/study notes: comments indicate this API is in flux (`chunk_id` origin and intrinsic status TODOs); correctness depends on mapping/build-id/ELF metadata consistency.
