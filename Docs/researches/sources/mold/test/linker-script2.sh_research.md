# Research: sources/mold/test/linker-script2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/linker-script2.sh`
Purpose: checks `INPUT(-lfoo)` inside a script respects `-L` search paths. Important symbols/config: archive `libfoo.a` in nested directory, script references `-lfoo`, final executable links. Dependencies/integration: library search from within script contents. Risks/study notes: helps distinguish script-relative vs search-path resolution.
