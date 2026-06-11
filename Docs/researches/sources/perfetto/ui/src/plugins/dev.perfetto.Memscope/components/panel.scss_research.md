# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/components/panel.scss

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/components/panel.scss`
Defines reusable panel chrome for Memscope: rounded bordered container, header/body spacing, title row, controls row, and placeholder styling. Important selectors include `.pf-memscope-panel__title-row`, `__header`, `__controls`, `__body`, and `.pf-memscope-placeholder`. Integration: shared by many dashboard tabs and profile breakdown output. Risk/study note: several descendant selectors assume `h2`/`p` structure supplied by `panel.ts` or compatible callers.
