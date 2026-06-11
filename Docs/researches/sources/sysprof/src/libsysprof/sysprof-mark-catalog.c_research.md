# Research: sources/sysprof/src/libsysprof/sysprof-mark-catalog.c

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-mark-catalog.c`
- Purpose: immutable summary object for a mark group/name plus its backing list model, exposed itself as a `GListModel`.
- Key symbols: stores `items`, `group`, `name`, and duration stats; `G_IMPLEMENT_INTERFACE(G_TYPE_LIST_MODEL, ...)` forwards list operations to `self->items`; getters expose min/max/average/median durations.
- Dependencies/integration: created by `sysprof_document_catalog_marks()` and consumable by list/flattening GTK models.
- Risks/study notes: “median” is whatever was passed in; this file does not compute or validate it; `dispose()` releases both metadata strings and the backing list model.
