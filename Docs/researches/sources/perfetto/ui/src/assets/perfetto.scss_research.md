# Research: sources/perfetto/ui/src/assets/perfetto.scss

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/assets/perfetto.scss`
- Purpose: top-level stylesheet entrypoint for the main Perfetto UI bundle.
- Important symbols/config: imports `typefaces`, `common`, `details`, and `perf_monitor` in a fixed order.
- Dependencies/integration: acts as a composition file rather than defining styles directly; import order determines cascade and variable/mixin availability.
- Risks/study notes: because this file is pure side-effect imports, accidental reorder/removal can cause subtle global-style regressions without obvious local diffs.
