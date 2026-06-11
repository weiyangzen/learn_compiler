# Research: sources/perfetto/ui/src/core/color_unittest.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/color_unittest.ts`
- Purpose: unit coverage for color conversion/manipulation helpers in `../base/color`.
- Important symbols: tests `HSLColor`, `HSLuvColor`, and `hslToRgb` for CSS string formatting, lighten/saturate bounds, alpha handling, and rough brightness thresholds.
- Dependencies/integration: validates low-level color utilities used elsewhere in UI theming.
- Risks/study notes: tests assert exact RGB strings for selected inputs, so conversion algorithm tweaks will be observable; brightness tests are intentionally coarse rather than numerically exact.
