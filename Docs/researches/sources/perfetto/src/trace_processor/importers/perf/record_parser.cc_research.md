# Research: sources/perfetto/src/trace_processor/importers/perf/record_parser.cc

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/record_parser.cc`
- Purpose: main `perf.data` record dispatcher for trace-processor perf import; routes `PERF_RECORD_*` payloads into sample, mmap, comm, and itrace handling, then writes normalized rows/mappings/counters into storage.
- Key symbols: `BuildCreateMappingParams` hardcodes `start_offset=0` and `load_bias=0`; `IsInKernel` maps profiling CPU modes; `ParseRecord` switches on `record.header.type`; `InternSample` validates required sample fields, updates threads, interns callchains, updates counters, and inserts into `perf_sample_table`.
- Dependencies/integration: heavy use of `TraceProcessorContext` services (`process_tracker`, `mapping_tracker`, `stack_profile_tracker`, `stats_tracker`, storage tables), `PerfTracker` for memory mappings, `Sample` parser, and `PerfEventAttr` counters.
- Risks/study notes: unknown record types increment stats and skip; AUX/AUXTRACE are expected to be handled before parsing and fatal here; missing mappings fall back to per-process dummy mappings, which preserves data but weakens symbolization; PC adjustment uses `ip-1` heuristic for non-leaf frames.
