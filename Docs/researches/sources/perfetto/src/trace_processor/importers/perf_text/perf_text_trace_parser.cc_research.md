# Research: sources/perfetto/src/trace_processor/importers/perf_text/perf_text_trace_parser.cc

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/perf_text/perf_text_trace_parser.cc`
- Purpose: final parser stage for perf text events; inserts CPU profile stack samples into storage.
- Key logic: resolves/update thread identity, optionally updates thread/process name from `comm`, and inserts into `cpu_profile_stack_sample_table`.
- Dependencies/integration: uses `ProcessTracker`, storage tables, and sorter sink API.
- Risks/study notes: parser assumes callsite resolution already happened in tokenizer; if `pid` is absent it only creates thread-level identity.
