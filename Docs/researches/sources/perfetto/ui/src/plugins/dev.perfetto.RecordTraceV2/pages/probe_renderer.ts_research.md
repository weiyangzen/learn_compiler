# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/probe_renderer.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/probe_renderer.ts`
Purpose: renders one probe card, its enable switch, optional image/description, and probe settings widgets. Important symbols: `Probe` Mithril component, `ProbeAttrs`, and `formatDescription()` which converts triple-backtick blocks into `<code>` nodes. Dependencies/integration: drives `ConfigManager.setProbeEnabled()`/`isProbeEnabled()`/`getProbeEnableDependants()` and uses generic widget `render()` methods from probe settings. Risks/study notes: the “compact” test uses `(probe.settings ?? []).length`, but `settings` is object-shaped, so empty objects will not count as compact; description formatting only recognizes bare ```...``` blocks and ignores language tags.
