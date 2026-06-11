# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_dvfs.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_dvfs.sql`
Purpose: computes DVFS residency metrics for any `* Frequency` counter tracks.

Important symbols/configuration: `freq_slice`, `freq_total_duration`, `dvfs_per_band_view`, `dvfs_per_freq_view`; final output is `AndroidDVFSMetric` with repeated frequency residency protos.

Dependencies/integration: scans generic `counter`/`track` tables, not Android-specific helper modules.

Risks: name matching via `GLOB "* Frequency"` is broad and schema/name dependent; duration percentages divide by total duration per track.

Study notes: generic track-based residency analysis.
