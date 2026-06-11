# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/styles.scss

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/styles.scss`
Defines page-wide Memscope layout and global overrides for nested widgets/grids/chips. Important selectors cover page container, hero/connect state, status dot animation, grid padding tweaks using `:has()`, hover-revealed profile button visibility, and `.pf-memscope-color-chip` mixed-color rendering. Integration role: this is the shared style substrate for all Memscope components/pages. Risks/study notes: use of `:has()` and `color-mix()` requires modern browser support; components like `ColorChip` depend on these global rules for final appearance.
