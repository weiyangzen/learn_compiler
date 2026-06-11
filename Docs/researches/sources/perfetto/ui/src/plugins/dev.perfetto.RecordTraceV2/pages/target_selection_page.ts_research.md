# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/target_selection_page.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/target_selection_page.ts`
Purpose: implements the “Overview” page, including platform/provider/target selection, preset and saved-config management, trace import, preflight checks, and session status UI. Important symbols: `targetSelectionPage()`, `OverviewPage`, `TransportSelector`, `RecordConfigSelector`, `TargetSelector`, `TargetDetails`, `SessionMgmtRenderer`, `SessionStateRenderer`, and `ObjToId`. Dependencies/integration: tightly coupled to `RecordingManager`, `PreflightCheckRenderer`, presets, config sharing, protobuf decoding, and modal/import helpers. Risks/study notes: restore flow is async and stateful, so provider/target restoration can race with platform changes; `TargetSelector.refreshTargets()` calls `setProvider()` without awaiting it; imported textproto parsing depends on `traceConfigToPb()` and shows modal errors only after parse failure.
