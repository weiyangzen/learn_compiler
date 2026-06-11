# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/tree_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/tree_demo.ts`
- Purpose: showcase for hierarchical `Tree`, nested `TreeNode`, `LazyTreeNode`, summaries, icons, popup-menu embedding, dynamic loading, and recursive lazy expansion.
- Important symbols/config: `recursiveTreeNode()`, `renderTree()`, `fetchData` async loaders, `unloadOnCollapse`, embedded `PopupMenu` on a SQL row, and mixed plain text/vnode `right` content.
- Dependencies/integration: `Tree`, `TreeNode`, `LazyTreeNode`, `PopupMenu`, `MenuItem`, `Anchor`, `PopupPosition`, icons, showcase harness.
- Risks: recursive lazy node generation can grow indefinitely by design; async loaders use artificial delay and no explicit error path. Good for stressing expand/collapse and lazy-mount behavior.
- Study notes: this file shows the widget is intended for heterogeneous row content, not just simple text trees.
