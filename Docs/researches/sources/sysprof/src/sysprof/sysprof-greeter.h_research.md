# Research: sources/sysprof/src/sysprof/sysprof-greeter.h

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-greeter.h`
Public declaration for the greeter window. Exposes only `SYSPROF_TYPE_GREETER` and `sysprof_greeter_new()`, keeping all behavior/template wiring private in the `.c`. Integration role: lightweight constructor header for app code. Study note: no public properties/actions are declared here; consumers treat it as an opaque widget.
