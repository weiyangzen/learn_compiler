# Research: sources/sysprof/src/sysprof/sysprof-frame-source.c

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-frame-source.c`
Standalone GLib `GSource` implementation approximating a frame clock at a target FPS for non-widget code. Important logic is custom `prepare/check/dispatch`, frame counting based on monotonic time, reset behavior when time jumps or stalls, and convenience constructors `sysprof_frame_source_add[_full]`. Dependencies are only GLib main-loop APIs. Integration role: reusable timing primitive for animations or periodic updates outside GTK frame clocks. Risks: `sysprof_frame_source_add_full()` accepts a `priority` parameter but never applies it to the source, so caller intent is ignored.
