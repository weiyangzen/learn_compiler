# Research: sources/perfetto/src/tracing/service/metatrace_writer.cc

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/service/metatrace_writer.cc`
- Purpose: drains base metatrace ring-buffer events into a tracing `TraceWriter`.
- Important symbols: `Enable()` registers a callback with `metatrace::Enable`, guarded by `started_`; `Disable()` tears down metatracing and writer ownership; `WriteAllAvailableEvents()` iterates ring-buffer records, emits `perfetto_metatrace` packets, and marks overruns; `WriteAllAndFlushTraceWriter()` flushes remaining events then the trace writer.
- Dependencies/integration: depends on `base::metatrace`, `TraceWriter`, `TaskRunner`, and protozero packet builders for `perfetto_metatrace`.
- Risks/study notes: only the first enabled instance succeeds because metatrace is global; event parsing depends on stable `type_and_id` encoding in metatrace records.
