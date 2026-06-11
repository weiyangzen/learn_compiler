# Research: sources/perfetto/ui/src/components/colorizer.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/components/colorizer.ts`
Centralized color selection utilities for threads, CPUs, slices, and random UI elements. Important exports include palette constants, `makeColorScheme()`, `materialColorScheme()`, `colorForThread()`, `colorForCpu()`, `randomColor()`, and `getColorForSlice()`; behavior is feature-flagged between a shared material palette and procedural HSLuv generation. Risks are UX consistency and cache/global-state coupling, not correctness-critical logic.
