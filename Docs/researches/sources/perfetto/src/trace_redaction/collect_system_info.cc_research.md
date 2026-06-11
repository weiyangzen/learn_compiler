# Research: sources/perfetto/src/trace_redaction/collect_system_info.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/collect_system_info.cc`
- Purpose: collects coarse system metadata from traces and derives a synthetic process/thread pool.
- Important symbols: `CollectSystemInfo::Begin/Collect/OnFtraceEvents`, `BuildSyntheticThreads::Build`.
- Dependencies: `Context.system_info`, `SyntheticProcess`, `FtraceEventBundle` cpu field.
- Integration role: builds the per-CPU synthetic thread mapping later used by thread-merging transforms and process-tree augmentation.
- Risks/study notes: current collection logic only inspects `ftrace_events.cpu`; missing `cpu` is treated as an error; `BuildSyntheticThreads` allocates one synthetic tgid plus one tid per CPU count.
