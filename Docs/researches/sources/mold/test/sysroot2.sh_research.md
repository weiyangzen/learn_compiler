# Research: sources/mold/test/sysroot2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/sysroot2.sh`
Purpose: tests sysroot resolution in nested linker scripts using both `=`-prefixed and plain absolute paths. Important symbols/config: top-level `a.script` uses `INPUT(=/foo/x.o)`, inner `b.script` under sysroot uses `INPUT(/foo/y.o)`; executable links under two sysroot spellings. Dependencies/integration: combined script/sysroot path normalization. Risks/study notes: comments are implicit in file structure.
