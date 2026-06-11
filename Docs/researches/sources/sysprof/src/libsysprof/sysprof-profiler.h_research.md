# Research: sources/sysprof/src/libsysprof/sysprof-profiler.h

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-profiler.h`
Purpose: public API for configuring and starting profiling sessions. Important symbols: constructor, spawnable getters/setters, `add_instrument()`, async `record_*()`, and privilege controls annotated `AVAILABLE_IN_49`. Dependencies: GIO async types, capture writer, instrument/recording/spawnable public headers. Integration: intended top-level API surface for embedding libsysprof. Study note: caller provides the destination `SysprofCaptureWriter`.
