# Research: sources/sysprof/src/sysprof/sysprof-callgraph-view-private.h

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof/sysprof-callgraph-view-private.h`
- Purpose: private structure/class declaration for a GTK widget that displays Sysprof callgraphs.
- Important symbols/config:
  - instance fields include current `SysprofDocument`, `SysprofCallgraph`, traceable models, three `GtkColumnView`s, sorters, filter, cancellable, reload source, and a set of view-mode booleans (`bottom_up`, `categorize_frames`, `hide_system_libraries`, `include_threads`, etc.).
  - class fields add `augment_size`, `augment_func`, and virtual `load()` / `unload()` hooks.
- Dependencies: libpanel, public `sysprof-callgraph-view.h`, GTK, Sysprof document/callgraph types.
- Integration role: core private state for one of the main analysis widgets in the GUI.
- Risks: many behavior switches are stored as bitfields with no visible invariants here; callgraph loading likely depends on consistent interaction among models/sorters/cancellable.
- Study notes: presence of both `traceables` and `utility_traceables/utility_summary` suggests the widget can present filtered or transformed callgraph data, not just a raw tree.
