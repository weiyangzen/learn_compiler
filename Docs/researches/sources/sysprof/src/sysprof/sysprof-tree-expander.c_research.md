# Research: sources/sysprof/src/sysprof/sysprof-tree-expander.c

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprof/sysprof-tree-expander.c`
- Purpose: custom `GtkWidget` implementing a tree row expander for Sysprof list/column views, with indentation, row icon switching, suffix/child slots, and optional context-menu popovers.
- Important symbols/configuration: `SysprofTreeExpander` stores `GtkTreeListRow`, `GMenuModel`, `icon`/`expanded_icon`, and internal widgets `expander`, `image`, `child`, `suffix`; installs properties like `list-row`, `expanded`, `icon`, `menu-model`; actions `listitem.toggle-expand`, `listitem.expand`, `listitem.collapse`.
- Dependencies/integration: tightly coupled to GTK4 internals via runtime `g_type_from_name("GtkBuiltinIcon")`, `"GtkColumnViewRowWidget"`, `"GtkListItemWidget"`; integrates with `GtkTreeListRow`, `GtkPopoverMenu`, `GtkGestureClick`, and row actions from surrounding list widgets.
- Risks/study notes: relies on private/internal GTK type names that can break across GTK versions; `PROP_EXPANDED` getter dereferences `self->list_row` without a null guard; `expander_contains_point()` mixes transformed `point.x/point.y` with original `x/y` for bounds checks; `set_child()` manually refs the child but later only unparents it, suggesting ownership/leak fragility.
