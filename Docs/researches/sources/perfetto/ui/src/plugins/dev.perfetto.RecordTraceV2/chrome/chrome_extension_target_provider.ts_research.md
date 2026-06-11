# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/chrome/chrome_extension_target_provider.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/chrome/chrome_extension_target_provider.ts`
- Purpose: provider exposing a single Chrome-extension-backed target for Chrome/ChromeOS.
- Important symbols: singleton `ChromeExtensionTarget`, `listTargets(platform)`, passthrough `getTrackEventDescriptor()`.
- Dependencies/integration: used by plugin bootstrap and Chrome record page.
- Risks/study notes: `runPreflightChecks()` is empty here, so target-specific checks must come from the target itself.
