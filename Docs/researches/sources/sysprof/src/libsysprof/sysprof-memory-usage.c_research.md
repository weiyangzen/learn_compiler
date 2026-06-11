# Research: sources/sysprof/src/libsysprof/sysprof-memory-usage.c

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-memory-usage.c`
- Purpose: instrument that periodically samples `/proc/meminfo` and emits Sysprof counters for system memory statistics.
- Key symbols/configuration: `counter_names[]` defines 11 counters; `MemStat` overlays named fields with `SysprofCaptureCounterValue[11]`; `mem_stat_parse()` tokenizes meminfo keys and converts units; `sysprof_memory_usage_record_fiber()` defines counters, reads `/proc/meminfo`, and writes samples every 0.5s until cancellation.
- Dependencies/integration: depends on `SysprofRecording`, capture-writer counter APIs, `libdex` async I/O/timers/cancellation, and a class-level `keys` hash mapping meminfo field names to struct offsets.
- Risks/study notes: sampled fields are fixed to the keys table; parser silently ignores unknown lines; “Used” is synthesized as `total - avail`; correctness depends on `dex_aio_read()` semantics for rereading `/proc/meminfo` repeatedly.
