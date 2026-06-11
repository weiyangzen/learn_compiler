# Research: sources/perfetto/src/java_sdk/main/cpp/example.cc

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/java_sdk/main/cpp/example.cc`
Purpose: native sample workload showing in-process Perfetto tracing using the C public API. It initializes track-event tracing, emits a few rendering events, stops tracing, and writes the trace file.

Important symbols/configuration: `EXAMPLE_CATEGORIES`, `PERFETTO_TE_CATEGORIES_DEFINE`, `InitializePerfetto`, `StartTracing`, `StopTracing`, `DrawPlayer`, `DrawGame`, and `run_main`. `TracingSession::Builder` enables `track_event` and category `"*"`, then events are emitted with `PERFETTO_TE_*` macros.

Dependencies: `utils.h`, `perfetto/public/producer.h`, track-event macros, C++ I/O/thread/chrono. Integration role: backing implementation for the Java sample and instrumentation test. Risks/study notes: output writing does not check open/write failures; sleeps make the sample slowish by design; stdout `printf` guidance mentions `example.pftrace` even though the output path is caller-provided.
