# Research: sources/perfetto/ui/src/widgets/tree.ts

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/perfetto/ui/src/widgets/tree.ts`
Purpose: Mithril tree widgets for aligned left/right hierarchical rows, plus lazy child loading; important symbols are `Tree`, `TreeNode`, `LazyTreeNode`, `TreeAttrs`, `TreeNodeAttrs`, `LazyTreeNodeAttrs`, and helpers `getClassNameForNode`, `renderRight`, `isCollapsed`. Dependencies: Mithril, `classNames`, `hasChildren`, and `tree.scss`; integration role is reusable UI infrastructure for expandable stats/details panes. Risks/study notes: `icon` is declared but never rendered, leaf gutters still toggle collapse state, `LazyTreeNode` has no fetch error/cancellation handling and relies on redraw behavior after async completion rather than calling `m.redraw()` explicitly.
