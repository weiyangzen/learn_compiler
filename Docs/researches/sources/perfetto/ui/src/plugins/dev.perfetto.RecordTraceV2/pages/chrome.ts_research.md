# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/chrome.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/chrome.ts`
- Purpose: Chrome browser recording subpage and complex category-selection widget for extension-provided/builtin categories, tags, presets, and privacy filtering.
- Important symbols/config: `chromeRecordSection()`, `chromeProbe()`, `ChromeCategoriesWidget`, `GROUPS`, `BUILTIN_CATEGORIES`, `DISABLED_PREFIX`, `TRACING_EXTENSION_URL`.
- Dependencies/integration: uses `TrackEventDescriptor` categories, multi-select widgets, chips, callouts, icons, privacy toggle, and builds both `track_event` and Chromium-specific data sources.
- Risks/study notes: `disabledTags` are mistakenly pushed into `enabledTags` when building `trackEventConfig`, likely a functional bug; runtime categories are fetched once and merged with existing selection state; builtin category list is explicitly version-stamped in comments.
