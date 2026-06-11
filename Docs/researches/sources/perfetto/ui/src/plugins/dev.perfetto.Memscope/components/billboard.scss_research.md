# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/components/billboard.scss

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/components/billboard.scss`
Defines the visual shell for Memscope stat cards: card container, large value row, label/description text, and signed delta coloring. Important classes are `.pf-memscope-billboard*`, with modifier classes `__delta--up` and `__delta--down` driven by TS. Integration is purely presentational for `billboard.ts` and other Memscope views. Risk/study note: nested `.pf-memscope-billboard__unit` and SCSS modifier selectors mean naming consistency with the component is required; there is no fallback styling if callers omit the expected structure.
