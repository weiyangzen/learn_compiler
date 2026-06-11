# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_jank_cause_map.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_jank_cause_map.ts`
- Purpose: singleton lookup table mapping EventLatency stage names to descriptions and possible jank-causing threads/processes.
- Important symbols: enums `CauseProcess` and `CauseThread`, `ScrollJankCause`, `EventLatencyStageDetails`, `ScrollJankCauseMap.initialize()`, `getEventLatencyDetails()`.
- Dependencies/integration: lazily populates from `chrome_scroll_jank_causes_with_event_latencies` via a Perfetto SQL module.
- Risks/study notes: callers must initialize before use; otherwise `ScrollJankCauseMap.instance` would be unset. Unknown process/thread strings are explicitly degraded to `UNKNOWN`.
