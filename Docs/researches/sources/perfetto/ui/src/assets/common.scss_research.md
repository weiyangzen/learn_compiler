# Research: sources/perfetto/ui/src/assets/common.scss

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/assets/common.scss`
- Purpose: shared global CSS baseline for the UI, defining root font/size variables and app-wide resets.
- Important symbols/config: imports `theme`; defines legacy sizing vars plus core font tokens like `--pf-font`, `--pf-font-compact`, `--pf-font-monospace`, and font sizes `xs` through `xxl`.
- Dependencies/integration: establishes global behavior for `html`, `body`, `body > main`, `pre`, `code`, headings, tables, buttons, and drag-overlay behavior via `body.filedrag::after`.
- Risks/study notes: `overflow: hidden` and `overscroll-behavior: contain` are global and can affect scrolling assumptions across the app; coarse-pointer mode disables text selection at the `html` level, which is useful for tablet gestures but broad.
