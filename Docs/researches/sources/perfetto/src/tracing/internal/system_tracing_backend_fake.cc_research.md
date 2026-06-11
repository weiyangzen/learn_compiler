# Research: sources/perfetto/src/tracing/internal/system_tracing_backend_fake.cc

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/internal/system_tracing_backend_fake.cc`
Purpose: stub implementation for targets where system tracing is unavailable. Both singleton getters immediately `PERFETTO_FATAL`.

Important symbols/config: fake `GetInstance()` methods for producer and consumer backends. Dependency is only base logging.

Integration notes: this is a link-time/platform fallback, not a runtime feature gate with graceful degradation. Any code path reaching it is treated as a build/configuration error.
