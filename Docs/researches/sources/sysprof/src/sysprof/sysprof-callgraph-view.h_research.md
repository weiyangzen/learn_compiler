# Research: sources/sysprof/src/sysprof/sysprof-callgraph-view.h

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-callgraph-view.h`
Public API for the abstract callgraph view type and its runtime-tunable filters. Exposes getters/setters for document, traceables, and flag-like view options that directly drive reloads in the `.c` file. Dependencies are GTK and Sysprof public headers. Study note: this header is the ABI contract for higher-level sections/widgets embedding a callgraph view; it intentionally hides template children and subclass vfuncs.
