# Research: sources/mold/test/linker-script5.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/linker-script5.sh`
Purpose: tests that scripts can resolve relative `INPUT(a.o)` against the script’s own directory. Important symbols/config: `b.script` and `a.o` both live under `$t/foo`; executable links without extra `-L`. Dependencies/integration: script-relative path handling. Risks/study notes: this differs intentionally from `linker-script3.sh`.
