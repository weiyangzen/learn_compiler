# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/presets.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/presets.ts`
Purpose: defines built-in recording presets per platform as serialized `RecordSessionSchema` objects. Important symbols: `Preset`, `ANDROID_PRESETS`, `LINUX_PRESETS`, `CHROME_PRESETS`, `PRESETS`, `getPresetsForPlatform()`, and the atrace/logcat category constants. Dependencies/integration: consumed by `RecordingManager.loadDefaultConfig()` and the overview page’s preset selector; preset `probes` entries must match probe ids and widget-setting keys elsewhere in the plugin. Risks/study notes: this file assumes stable probe ids/settings strings; mismatches with actual probe registrations would silently break preset application.
