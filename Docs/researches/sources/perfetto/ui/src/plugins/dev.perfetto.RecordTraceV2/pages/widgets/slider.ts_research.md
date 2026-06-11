# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/widgets/slider.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/widgets/slider.ts`
Purpose: reusable fixed-choice slider/number-input probe setting, including a time-entry mode. Important symbols: `Slider`, `SliderAttrs`, `POLL_INTERVAL_SLIDER`, `_value`, `setValue()`, `onTimeValueChange()`, and `onSliderChange()`. Dependencies/integration: rendered widely across probe pages and serializes as a raw number. Risks/study notes: `deserialize()` accepts any numeric value, even if not in `attrs.values`; the range slider then approximates via nearest-greater index, so off-list restored values can produce mismatched slider/spinner state.
