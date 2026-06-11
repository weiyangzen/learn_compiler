# Research: sources/mold/test/reverse-sections.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/reverse-sections.sh`
Purpose: checks `--reverse-sections` reverses constructor section ordering across object files. Important symbols/config: six static objects with constructors printing `foo1`..`foo6`; default order is source order, reversed link outputs `foo5 foo6 foo3 foo4 foo1 foo2`. Dependencies/integration: section ordering feature with runtime-visible effect. Risks/study notes: good illustration of constructor ordering sensitivity.
