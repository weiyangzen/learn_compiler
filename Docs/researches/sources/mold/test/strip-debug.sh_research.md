# Research: sources/mold/test/strip-debug.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/strip-debug.sh`
Purpose: checks `--strip-debug` removes debug sections but keeps non-debug symbols like `bar`. Important symbols/config: object compiled `-g` with static `foo`, global `bar`, `main`; final executable should lack `.debug_info` yet retain `bar` symbol. Dependencies/integration: selective stripping feature. Risks/study notes: distinct from full stripping.
