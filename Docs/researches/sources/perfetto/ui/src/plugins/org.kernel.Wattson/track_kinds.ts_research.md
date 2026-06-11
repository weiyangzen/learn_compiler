# Research: sources/perfetto/ui/src/plugins/org.kernel.Wattson/track_kinds.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/plugins/org.kernel.Wattson/track_kinds.ts`
- Purpose: central constants for Wattson-specific track tagging.
- Important symbols: `CPUSS_ESTIMATE_TRACK_KIND`, `GPUSS_ESTIMATE_TRACK_KIND`, `TPUSS_ESTIMATE_TRACK_KIND`, `WATTSON_THREAD_TRACK_KIND`.
- Integration role: shared contract between track registration code and selection aggregators/probes.
- Risk/study note: pure string constants; typos elsewhere will not be caught unless they import these names.
