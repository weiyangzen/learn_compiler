# Research: sources/perfetto/ui/src/test/chrome_rendering_desktop.test.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/test/chrome_rendering_desktop.test.ts`
- Purpose: serial screenshot tests for a desktop Chrome rendering trace, including track expansion and slice-flow visualization.
- Important flows: open `chrome_rendering_desktop.pftrace`, expand `Browser 12685`, search/select `GenerateRenderPass`, trigger flow visualization with `f`.
- Integration role: regression coverage for Chrome rendering UI paths and flow overlays.
- Risk/study note: relies on helper search behavior and specific track naming.
