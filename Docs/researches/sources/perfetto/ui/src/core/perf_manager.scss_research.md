# Research: sources/perfetto/ui/src/core/perf_manager.scss

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/perf_manager.scss`
- Purpose: styling for the in-app performance stats overlay.
- Important symbols/config: `.pf-perf-stats` fixed panel, internal button/table styling, close button positioning.
- Dependencies/integration: paired with `perf_manager.ts`.
- Risks/study notes: fixed width (`600px`) and high `z-index` are explicit UI tradeoffs; likely desktop-oriented.
