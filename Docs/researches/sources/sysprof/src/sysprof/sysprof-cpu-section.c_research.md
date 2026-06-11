# Research: sources/sysprof/src/sysprof/sysprof-cpu-section.c

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-cpu-section.c`
CPU-focused `SysprofSection` with template-bound scrubber and two column views. Main logic is disposal cleanup for models and default sorting of the event list by `time_column`. Dependencies include charts, time scrubber/filtering, line/span layers, CPU info, and counter document types. Integration role: orchestrates a richer CPU detail page while deferring rendering/data binding to templates. Risk: logic is thin here, so actual semantics depend on template expressions and model wiring not shown.
