# Research: sources/perfetto/ui/src/bigtrace/pages/editor_tab_view.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/pages/editor_tab_view.ts`
Thin Mithril view/orchestrator for a query tab: it wires `SplitPanel`, editor toolbar, persistence toggle, limit input, warning callout, and bottom `renderResultsPanel()`. Key symbols are `EditorTabView`, `renderEditorPanel()`, and `attachAsyncDataSource()`, which rebuilds async state for history-restored tabs using `endpointStorage`, `BigtraceQueryClient`, `BigtraceAsyncDataSource`, and `QueryRunner.startPolling()`. Integration-wise it mutates `BigTraceEditorTab` directly and updates history/tab naming before dispatch; risk points are pervasive in-place state mutation, first-render side effects in `view()`, and the quote warning being heuristic-only.
