# Research: sources/mold/test/hash-style-sysv.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/hash-style-sysv.sh`
Purpose: tests `--hash-style=sysv` for both a shared library and a consumer executable. Important symbols/config: `hello()` in DSO, exe calls it and runs successfully. Dependencies/integration: runtime smoke test for legacy SysV hash tables. Risks/study notes: complements GNU/both/none coverage elsewhere.
