# Research: sources/mold/test/dt-needed.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/dt-needed.sh`
Purpose: checks DT_NEEDED name selection from explicit DSOs vs `-l` search and SONAME presence. Important symbols/config: `libfoo.so` has soname `libfoo`, `libbar.so` has none; executable dynamic tags differ accordingly. Dependencies/integration: validates loader-facing dependency names. Risks/study notes: when SONAME is absent, path/basename behavior becomes important.
