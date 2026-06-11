# Research: sources/perfetto/src/trace_processor/importers/proto/perf_sample_tracker.h

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/perf_sample_tracker.h`
- Purpose: declares the tracker that memoizes perf sampling stream metadata across sequence/cpu combinations.
- Key symbols: `SamplingStreamInfo`, `CpuSequenceState`, `SequenceState`, `GetSamplingStreamInfo`.
- Dependencies/integration: relies on `TracePacketDefaults_Decoder` and profiler/track table ids.
- Risks/study notes: state is cached by trace sequence id, so callers must use stable sequence ids matching producer semantics.
