# Research: sources/sysprof/src/libsysprof-capture/sysprof-collector.h

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-collector.h`
- Purpose: public API for emitting profiling events from instrumented code.
- Important symbols/configuration: `sysprof_collector_init()`, `sysprof_collector_is_active()`, allocation/sample/trace capture, mark/log helpers, formatted variants with `SYSPROF_PRINTF`, and counter request/define/set APIs.
- Dependencies/integration: built on the capture structs and collector implementation; intended as the lightweight runtime-facing layer, distinct from the file writer.
- Risks/study notes: most functions are fire-and-forget `void`, so callers cannot observe dropped events or transport failures. Availability macros show the collector surface was added incrementally starting in 3.36.
