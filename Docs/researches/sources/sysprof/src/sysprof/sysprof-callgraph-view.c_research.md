# Research: sources/sysprof/src/sysprof/sysprof-callgraph-view.c

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-callgraph-view.c`
Abstract `GtkWidget` implementing the main callgraph browser UI: functions list, callers list, descendants tree, and utility side-channel models (`utility-summary`, `utility-traceables`). Core symbols are the large GObject property surface controlling `SysprofCallgraphFlags`, async reload pipeline (`sysprof_callgraph_view_queue_reload()` -> `sysprof_document_callgraph_async()` -> `reload_cb`), and selection handlers that lazily fetch descendants, summaries, and traceables. Dependencies are GTK4 list/tree/sort models, `libpanel`, Sysprof document/callgraph/frame/symbol APIs, and template resources. Integration role is “controller widget” between profiling data and bound UI templates; subclass hooks `load`, `unload`, `augment_func`, `augment_size` allow specialized views. Risks: reload churn/cancellation races, silent async errors mostly logged/ignored, and `set_traceables()` only updates signal target/notify here, so external reload behavior depends on signal binding firing.
