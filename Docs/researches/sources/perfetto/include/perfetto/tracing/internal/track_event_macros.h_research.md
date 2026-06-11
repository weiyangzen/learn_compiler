# Research: sources/perfetto/include/perfetto/tracing/internal/track_event_macros.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/internal/track_event_macros.h`
- Purpose: preprocessor layer that turns user-facing trace macros into efficient category checks and calls into `TrackEvent`.
- Important symbols: category declaration/storage macros, `PERFETTO_GET_CATEGORY_INDEX`, `PERFETTO_INTERNAL_TRACK_EVENT_WITH_METHOD`, scoped-event helper macros, `PERFETTO_INTERNAL_CATEGORY_ENABLED`, `PERFETTO_INTERNAL_ADD_EMPTY_EVENT`.
- Dependencies/integration: depends on category registries, `TrackEventDataSource`, compiler/buildflag branches, and the current `PERFETTO_TRACK_EVENT_NAMESPACE`.
- Risks/study notes: compile-time registry lookup intentionally fails builds for unknown categories. There are compiler-specific fallbacks for GCC/MSVC and explicit workarounds for Clang/Windows and GCC constexpr-lambda bugs. Macro expansion is heavily tuned for binary size and fast disabled-path branching.
