# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/advanced.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/advanced.ts`
- Purpose: advanced recording subpage defining extra ftrace tuning and process/thread association probes.
- Important symbols/config: `ADV_PROC_ASSOC_PROBE_ID`, `ADV_PROC_ASSOC_BUF_ID`, `PROC_STATS_DS_NAME`, `ADV_FTRACE_PROBE_ID`, `ftraceCfg()`, `procThreadAssociation()`.
- Dependencies/integration: uses `Toggle`, `Slider`, `TypedMultiselect`, `TraceConfigBuilder`; other probes depend on these IDs.
- Risks/study notes: process/thread association allocates a derived auxiliary buffer sized from the default buffer; advanced ftrace settings mutate the shared `linux.ftrace` config directly.
