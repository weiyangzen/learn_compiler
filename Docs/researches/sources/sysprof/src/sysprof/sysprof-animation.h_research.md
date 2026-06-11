# Research: sources/sysprof/src/sysprof/sysprof-animation.h

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof/sysprof-animation.h`
- Purpose: public header for the animation subsystem.
- Important API: `SysprofAnimationMode` enum, lifecycle methods, property addition, varargs animation helpers, and duration heuristic helper.
- Dependencies: `gdk/gdk.h` for `GdkFrameClock` and `GdkMonitor`.
- Integration role: enables other GUI components to animate arbitrary GObject properties without owning frame scheduling code.
- Risks: varargs API is convenient but type-unsafe.
- Study notes: object type derives from `GInitiallyUnowned`, matching GTK-style floating refs.
