# Research: sources/sysprof/src/libsysprof/sysprof-sampler.c

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-sampler.c`
Purpose: perf-based CPU sampling instrument that turns perf records into Sysprof capture samples/process/map events. Important symbols/config: per-recording `StreamData` with lost-sample counter, required policy `org.gnome.sysprof3.profile`, prepare logic with fallback from MMAP2 to MMAP and hardware to software events, `sysprof_sampler_perf_event_stream_cb()`, and early per-CPU stream enablement. Dependencies: perf-event-stream layer, recording internals, Linux perf constants, capture writer. Integration: primary sampling data source for profiling sessions. Risks/study notes: build-id hex formatting in the `PERF_RECORD_MMAP2` branch appears to write to `&build_id[len*2]` each iteration instead of advancing by `i*2`; partial per-CPU stream failures are tolerated unless all streams fail; pre-start samples are filtered using `recording->start_time`.
