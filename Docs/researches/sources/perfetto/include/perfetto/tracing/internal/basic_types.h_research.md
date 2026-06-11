# Research: sources/perfetto/include/perfetto/tracing/internal/basic_types.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/internal/basic_types.h`
- Purpose: tiny internal constants/types shared across tracing internals.
- Important symbols: `BufferId` (`uint16_t`), `TracingBackendId` (`size_t`), `kMaxDataSources = 32`, `kMaxDataSourceInstances = 8`.
- Dependencies/integration: `DataSourceStaticState`, TLS arrays, and muxer iteration logic all size themselves from these limits.
- Risks/study notes: these hard limits are load-bearing for storage layout and bitmaps; comments note `BufferId` must stay in sync with another definition checked elsewhere.
