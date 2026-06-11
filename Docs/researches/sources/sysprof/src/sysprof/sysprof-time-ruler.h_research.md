# Research: sources/sysprof/src/sysprof/sysprof-time-ruler.h

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-time-ruler.h`
Purpose: Public API for the timeline ruler widget.
Important symbols/configuration: Constructor, session accessor, and hover-label helper.
Dependencies/integration: Used by the scrubber to show current pointer time.
Risks/study notes: `get_label_at_point()` is UI-coordinate dependent and returns newly allocated strings.
