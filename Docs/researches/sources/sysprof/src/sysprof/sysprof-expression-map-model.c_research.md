# Research: sources/sysprof/src/sysprof/sysprof-expression-map-model.c

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-expression-map-model.c`
Custom `GListModel`/`GtkSectionModel` adapter that maps each source-model item through a `GtkExpression`, caches the resulting object, and watches the expression for per-item changes. Important structures are `ItemData`, `WatchData`, `mapped_items` as a `GSequence`, and the model/expression setter paths that rebuild caches and forward `items-changed`/`sections-changed`. Dependencies are GTK expressions/watches, GListModel, and GSequence. Integration role: lets UI/model code project list items into derived objects while remaining live-updating. Risks: expression evaluation failures abort via `g_error()`, watch notifications rescan the full model linearly to rediscover the changed item, and watch callbacks hold raw item/self pointers whose lifetime assumptions depend on model/watch behavior.
