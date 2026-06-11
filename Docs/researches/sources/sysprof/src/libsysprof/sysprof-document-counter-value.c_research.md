# Research: sources/sysprof/src/libsysprof/sysprof-document-counter-value.c

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-counter-value.c`
Wraps one timed counter sample as a final `GObject` with properties for time, offset, typed numeric value, formatted string, and back-reference to the owning counter. The main visible risk is lifecycle: the object refs `self->counter` in `_new()` but defines no finalize/dispose to unref it, which would leak references if these wrappers are created heavily.
