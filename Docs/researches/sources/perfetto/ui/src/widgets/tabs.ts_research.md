# Research: sources/perfetto/ui/src/widgets/tabs.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/tabs.ts`
- Purpose: full-featured tabs widget with controlled/uncontrolled active state, close buttons, hover menus, inline rename, drag-reorder, new-tab affordance, and right-side content.
- Key symbols: `TabsTab` bundles handle and content; `TabsAttrs` includes callbacks for change/close/rename/reorder/new-tab; `TabHandle` encapsulates per-tab interaction wiring.
- Dependencies/integration: uses `Button`, `PopupMenu`, `PopupPosition`, `Icon`, `Icons`, `Gate`, `isEmptyVnodes`, `maybeUndefined`, `classNames`; content rendering keeps all tab bodies mounted through `Gate`.
- Risks/study notes: uncontrolled active state is updated on pointerdown, not click; rename only works when `title` is a string; drag/drop reorder computes insertion by `beforeKey`, so parent must re-materialize tab order correctly; middle-click close is wired through `onauxclick`.
