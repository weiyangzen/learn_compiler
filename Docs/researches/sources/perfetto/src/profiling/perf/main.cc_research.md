# Research: sources/perfetto/src/profiling/perf/main.cc

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/profiling/perf/main.cc`
Minimal process entrypoint that forwards `argc/argv` to `perfetto::TracedPerfMain`. Purpose is separation of binary main from implementation logic in `traced_perf.cc`. Integration role is purely executable wiring; no configuration or error handling lives here.
