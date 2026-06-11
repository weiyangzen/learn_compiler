# Research: sources/mold/test/linker-script6.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/linker-script6.sh`
Purpose: same as the previous test but with leading blank lines in the script. Important symbols/config: `b.script` begins with whitespace then `INPUT(a.o)`. Dependencies/integration: parser robustness plus script-relative lookup. Risks/study notes: whitespace handling regression.
