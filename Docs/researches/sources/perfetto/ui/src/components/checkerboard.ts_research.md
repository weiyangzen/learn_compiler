# Research: sources/perfetto/ui/src/components/checkerboard.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/components/checkerboard.ts`
Canvas helpers for painting “Loading...” checkerboard placeholders. `checkerboard()` fills a range and centers cached text width; `checkerboardExcept()` paints everything outside a live interval. Main note: `LOADING_TEXT_WIDTH` is cached globally per process/font assumption.
