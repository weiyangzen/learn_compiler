# Research: sources/perfetto/src/trace_processor/importers/ftrace/thermal_tracker.cc

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/thermal_tracker.cc`
- Purpose: converts generic thermal and Samsung Exynos ACPM thermal events into temperature/cooling counters.
- Important symbols: static zone-name table `kAcpmThermalZones`; `ParseThermalTemperature` and `ParseCdevUpdate` use common predefined track blueprints; `ParseThermalExynosAcpmBulk` and `ParseThermalExynosAcpmHighOverhead` emit two counters each (temperature and cooling state) and attach `thermal_zone_id`.
- Dependencies/integration: relies on `TrackTracker`, `EventTracker`, `ArgsTracker`, stats, and pbzero `thermal` / `thermal_exynos` payloads.
- Risks/study notes: Exynos bulk path ignores external event timestamp and uses embedded `event.timestamp()` directly, unlike `HighOverhead` which uses the caller timestamp; this asymmetry matters when studying clock provenance. Zone ids outside the fixed 7-element table are dropped with stats only.
