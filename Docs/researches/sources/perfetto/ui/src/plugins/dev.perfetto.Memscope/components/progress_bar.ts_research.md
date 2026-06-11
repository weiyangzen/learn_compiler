# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/components/progress_bar.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/components/progress_bar.ts`
Purpose: render a clamped 0..100 percentage bar with optional label/value/suffix. Important symbols are `ProgressBarAttrs` and `ProgressBar`; it defaults the right-hand value to one decimal percent and clamps using `base/math_utils.clamp`. Dependencies: Mithril plus `progress_bar.scss`. Integration role: currently used in the profile page to show ring-buffer occupancy. Risk/study note: import path `../../../base/math_utils` is notable because this file is nested under `plugins/.../components`; path correctness matters for build stability.
