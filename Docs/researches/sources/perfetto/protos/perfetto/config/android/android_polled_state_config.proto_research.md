# Research: sources/perfetto/protos/perfetto/config/android/android_polled_state_config.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/config/android/android_polled_state_config.proto`
- Purpose: legacy config schema for polling Android display state.
- Important symbols: `poll_ms`.
- Integration role: backward-compatibility data source; comments say `AndroidSystemPropertyConfig` should be preferred instead.
- Risks: polling too frequently is discouraged (`> 100ms` required) and this path is already marked as legacy.
