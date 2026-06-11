# Research: sources/sysprof/src/libsysprof/sysprof-tracefd-consumer.h

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof-tracefd-consumer.h`
- Public opaque instrument type with constructor `sysprof_tracefd_consumer_new(int trace_fd)`.
- API contract explicitly transfers FD ownership to the instrument.
- Study note: this is an ABI-facing hook for feeding extra capture streams into profiling sessions.
