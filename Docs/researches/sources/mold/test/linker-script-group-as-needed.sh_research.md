# Research: sources/mold/test/linker-script-group-as-needed.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/linker-script-group-as-needed.sh`
Purpose: validates `GROUP(AS_NEEDED(...))` linker scripts used as archives/libraries. Important symbols/config: script archive `libscript.a` wraps `libB.so`; exe linked via `-lscript` and `-l:libscript.a` must run without pulling unnecessary deps. Dependencies/integration: script parsing plus archive-name lookup. Risks/study notes: odd stray `$AR` line appears inert in provided snippet.
