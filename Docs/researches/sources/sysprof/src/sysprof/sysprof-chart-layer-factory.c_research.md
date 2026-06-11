# Research: sources/sysprof/src/sysprof/sysprof-chart-layer-factory.c

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-chart-layer-factory.c`
Construct-only helper object that loads a GTK template from a resource or raw `GBytes` and applies it to chart-layer items via `gtk_builder_extend_with_template()`. Key configuration is `scope`, `resource`, `bytes`, plus `constructed()` logic that lazily resolves resources into bytes. Dependencies are GTK builder internals and `SysprofChartLayerItem`. Integration role: lets `SysprofChart` instantiate per-model-item chart layers declaratively from UI templates. Risks: failures are warnings/critical logs rather than recoverable errors, and template extension relies on fairly specialized GTK builder behavior.
