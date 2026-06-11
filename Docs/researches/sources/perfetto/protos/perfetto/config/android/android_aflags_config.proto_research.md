# Research: sources/perfetto/protos/perfetto/config/android/android_aflags_config.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/config/android/android_aflags_config.proto`
- Purpose: config schema for the `android.aflags` data source.
- Important symbols: `AndroidAflagsConfig.poll_ms`.
- Integration role: controls snapshot vs periodic capture of Android `aconfig` flags.
- Risks: comments warn each poll is expensive and require `poll_ms > 1000` if periodic, so aggressive polling is a correctness/perf hazard.
- Study notes: absent or zero means capture once at trace start.
