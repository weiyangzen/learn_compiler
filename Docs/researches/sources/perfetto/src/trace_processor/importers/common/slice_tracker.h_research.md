# Research: sources/perfetto/src/trace_processor/importers/common/slice_tracker.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/slice_tracker.h`
Declares the slice tracker API, typed helpers, legacy unnestable mode, callback hook, and internal stack/arg translation structures. Important configuration: `kPendingDuration = -1`, `TrackInfo` tracks legacy unnestable metadata, and `OnSliceBeginCallback` allows external observers. Integration role is generic duration/instant slice construction across many importers. Study note: typed `BeginTyped`/`ScopedTyped` allow reuse with table-specific row types while preserving the same stacking machinery.
