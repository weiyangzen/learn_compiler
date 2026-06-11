# Research: sources/sysprof/src/sysprof/sysprof-tree-expander.h

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprof/sysprof-tree-expander.h`
- Purpose: public API for the tree-expander widget.
- Important symbols/configuration: `G_DECLARE_FINAL_TYPE`, constructor `sysprof_tree_expander_new()`, accessors for menu model, icons, child/suffix widgets, list row, item extraction, and popover display.
- Dependencies/integration: exposes only GTK/GIO-facing types (`GtkWidget`, `GtkTreeListRow`, `GtkPopover`, `GMenuModel`, `GIcon`), making this widget reusable from UI templates or list factories.
- Risks/study notes: header matches most implementation surface cleanly; ownership semantics for child/suffix/list row are implicit and need checking at call sites.
