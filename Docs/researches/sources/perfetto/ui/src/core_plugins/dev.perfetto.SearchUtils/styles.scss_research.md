# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.SearchUtils/styles.scss

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.SearchUtils/styles.scss`
- Purpose: styles the benchmark page layout, comparison tables, per-method tables, and diff detail blocks.
- Important symbols/config: `.pf-search-benchmark-*` hierarchy; diff details use CSS vars `--line-color` and `--subtle-foreground-color` distinct from many other files’ `--pf-*` vars.
- Dependencies/integration/risks: coupled to benchmark-page markup. Risk: mixed variable naming may make theming inconsistent if those generic vars are absent.
