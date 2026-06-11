# Research: sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/styles.scss

Source group: `group-007586-ca45433a9824`
Grouped report: `Docs/researches/groups/group-007586-ca45433a9824_research.md`

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/styles.scss`
Purpose: visual system for Heap Dump Explorer layouts, cards, grids, badges, bitmap cards, sections, and utility classes. Important symbols/config: root `.pf-hde-page` theme tokens, `.pf-hde-main` flex/tabs sizing, section/card styles, path-entry indentation using CSS var `--pf-hde-depth`, duplicate-grid fixed height, hover-revealed column info icon styles. Dependencies: Perfetto global theme variables and widget classnames like `.pf-tabs__content` and `.pf-data-grid`. Integration role: makes the explorer’s mixed tabs/cards/grids behave correctly in constrained-height layouts, especially DataGrid fill/scroll behavior. Risks/study notes: several selectors depend on internal widget DOM/class structure; fixed heights (`400px`, `calc(100vh - 200px)`) are pragmatic but brittle if surrounding shell dimensions change.
