# Research: sources/sysprof/src/libsysprof/sysprof-document-mark.c

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-mark.c`
Frame subtype for marks/spans that exposes duration, computed end time, group, name, and message, and overrides tooltip generation to show timestamp plus humanized duration. The duration formatter is custom and permissive, so negative or unusual durations may still propagate into tooltips and end-time math.
