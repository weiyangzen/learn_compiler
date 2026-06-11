# Research: sources/perfetto/ui/src/plugins/org.kernel.Wattson/index.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/plugins/org.kernel.Wattson/index.ts`
- Purpose: main Wattson plugin that detects supported subsystems, registers estimate/process/thread/package aggregators, creates subsystem estimate tracks, and optionally pins top power threads from route metrics.
- Important symbols/config: plugin id `org.kernel.Wattson`; static `windowsOfInterest`; detection helpers `hasWattson*Support`; `WINDOW_MAP`; `makeWattsonEstimateTrack`; `pinThreadPowerTracks`.
- Dependencies: `CounterTrack`, `SliceTrack`, aggregation-tab factory, Wattson-specific aggregators/utilities, track kinds, warning helpers, route args in `onActivate`, and multiple trace-processor Wattson modules.
- Integration role: orchestration layer for the Wattson feature set, spanning route-time activation, trace-time support probing, track registration, workspace grouping, and area-selection analytics.
- Risks: startup behavior depends on many module probes; partial support paths are complex. `windowsOfInterest` is static mutable state, so correct clearing is important across traces/sessions.
