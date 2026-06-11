# Research: sources/mold/test/dynamic-linker.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/dynamic-linker.sh`
Purpose: validates `.interp` creation rules. Important symbols/config: bare `_start` linked with no dynamic linker yields no `.interp`; `--dynamic-linker=/foo/bar` adds one; `-static` suppresses it again. Dependencies/integration: direct mold invocation without CRT. Risks/study notes: demonstrates that explicit interpreter is ignored for static outputs.
